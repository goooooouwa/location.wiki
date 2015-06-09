Recently I encountered an issue when running our product's rspec tests. The issue is: occasionally one test would fail when running full rspec tests.

The failing test is `cache_refresh_worker_spec.rb` and the failure message is
```ruby
RSpec::Mocks::MockExpectationError: Resque Client connected to redis://localhost:6379/0 received :enqueue with unexpected arguments
  expected: (UserSerializationCacheWorker, 1054)
       got: (EventSerializationCacheWorker, 1054)
./spec/workers/cache_refresh_worker_spec.rb:14:in `block (4 levels) in <top (required)>'
```

Highlights of relevant code
```ruby
### file: cache_refresh_worker_spec.rb
let(:object) { double id: 42 }
before do
  # ...
  allow(Resque).to receive(:peek).and_return []
  # ...
end

[EventSerializationCacheWorker, UserSerializationCacheWorker].each do |worker|
  context 'job has not been queued up' do
    it 'adds the job to the queue' do
      expect(Resque).to receive(:enqueue).with(worker, object.id)
      CacheRefreshWorker.perform
    end
  end
end

### file: cache_refresh_worker.rb
class CacheRefreshWorker
  include BaseWorker
  # ...

  class << self
    def perform
      enqueue_workers_with_ids EventSerializationCacheWorker, event_ids
      enqueue_workers_with_ids UserSerializationCacheWorker, User.all.map(&:id)
    end


### file: base_worker.rb
module BaseWorker
  # ...

  module ClassMethods
    def enqueue *args
      Resque.enqueue(self, *args) unless already_enqueued? *args
      # ...
    end

    def already_enqueued? *args
      jobs.any? { |job| job_args(job) == args }
    end

    private

    # ...

    def jobs
      @jobs ||= Resque.peek @queue, 0, queue_size
    end
```

Observations
Basically the failure message says we didn't see `Resque`'s `enqueue` method get called with parameter `(UserSerializationCacheWorker, 42)`, not even once, what we only see is `Resque`'s `enqueue` method get called with parameter `(EventSerializationCacheWorker, 42)`. So why didn't `Resque`'s `enqueue` method get called with parameter `(UserSerializationCacheWorker, 42)`?
I guess it might because `already_enqueued? *args` returns `true` in `UserSerializationCacheWorker`.

Key breaking point
After watching the `already_enqueued? *args` while running full rspec tests several times, it does surprisingly return `true` once in a while. But how? We have already `allow(Resque).to receive(:peek).and_return []`, so `jobs` should always return `[]` and `already_enqueued? *args` should always be `false`.


- It means `OrganizationStatusSpec` effects the Resque task queue `user_serialization_caches` which `CacheRefreshWorker` uses to determine whether to call `Resque.enqueue` or not. But how? Rspec setup&clean environment for each test. How would one test effects the other?

### Bug reproduction
Steps:

1. set object id in `CacheRefreshWorkerSpec` equal to user_id in `OrganizationStatusSpec`
2. run full test
3. if OrganizationStatusSpec is run before CacheRefreshWorkerSpec, the bug will occur

### Breaking point
I noticed 

### Conclusion
The root cause is the `jobs` method in `BaseWorker` module.
```ruby
def jobs
  @jobs ||= Resque.peek @queue, 0, queue_size
end
```
it's set by `OrganizationStatusSpec`, and only one instance exist which is initialised by Resque, so Resque.peek is not taking effect