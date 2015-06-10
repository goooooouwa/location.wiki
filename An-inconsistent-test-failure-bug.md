Recently I encountered an bug that causes an inconsistent test failure when running full rspec tests( which should pass with no failure).

### Failure message
The failing test is `adds the job to the queue` in `cache_refresh_worker_spec.rb` and the failure message is
```ruby
RSpec::Mocks::MockExpectationError: Resque Client connected to redis://localhost:6379/0 received :enqueue with unexpected arguments
  expected: (UserSerializationCacheWorker, 42)
       got: (EventSerializationCacheWorker, 42)
./spec/workers/cache_refresh_worker_spec.rb:14:in `block (4 levels) in <top (required)>'
```

### Highlights of relevant code
```ruby
# file: cache_refresh_worker_spec.rb
describe CacheRefreshWorker do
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

# file: cache_refresh_worker.rb
class CacheRefreshWorker
  include BaseWorker
  # ...

  class << self
    def perform
      enqueue_workers_with_ids EventSerializationCacheWorker, event_ids
      enqueue_workers_with_ids UserSerializationCacheWorker, User.all.map(&:id)
    end

    private

    def enqueue_workers_with_ids worker, ids
      ids.each { |id| worker.enqueue id }
    end

# file: user_serialization_cache_worker.rb
class UserSerializationCacheWorker
  include BaseWorker

# file: base_worker.rb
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

### Starting point
Basically the failure message says we didn't see `Resque`'s `enqueue` method got called with parameter `(UserSerializationCacheWorker, 42)`, not even once. What we only saw is `Resque`'s `enqueue` method got called with parameter `(EventSerializationCacheWorker, 42)`.

So why didn't `enqueue` method get called with parameter `(UserSerializationCacheWorker, 42)`? My guess is it might because `already_enqueued? *args` returns `true` in `UserSerializationCacheWorker`. Let's dig in.

### Key breaking point
After watching the `already_enqueued? *args` while running full tests many times, it did surprisingly return `true` once in a while. But how? We have already set `allow(Resque).to receive(:peek).and_return []`, so `jobs` should always return `[]` and `already_enqueued? *args` should always be `false`.

Then I noticed the weird spot. Inside `jobs` method, the `@jobs` [class instance variable](http://thoughts.codegram.com/understanding-class-instance-variables-in-ruby/) is an array of Resque tasks but `Resque.peek @queue, 0, queue_size` returns `[]`. `@jobs` is set somewhere else. Where else in tests does touch `UserSerializationCacheWorker`?

After setting some breakpoints, I found that tests in `organization_status_spec.rb` hit the `UserSerializationCacheWorker`'s `enqueue` method.

### Hightlights of relevant code
```ruby
# file: organization_status_spec.rb
describe OrganizationStatus do
  # ...
  let(:user_id) { 1 }
  # ...
describe "#update" do
    # ...
    it "deletes the user cache" do
      # ...
      organization_status_object.update({organization_status_type_id: 2})
    end

# file: organization_status.rb
class OrganizationStatus < BaseModel
  # ...
  def update params={}
    # ...
    save
  end

# file: base_model.rb
class BaseModel
  # ...
  def save
    save!
    # ...
  end

# file: organization_status.rb
class OrganizationStatus < BaseModel
  # ...
  def save!
    # ...
    user.cache_serialization
    # ...
  end

# file: user.rb
class User < BaseModel
  # ...
  def cache_serialization
    UserSerializationCacheWorker.enqueue id
  end
```

### Conclusion
The root cause is the `jobs` method in `BaseWorker` module:
```ruby
def jobs
  @jobs ||= Resque.peek @queue, 0, queue_size
end
```
The `@jobs` class instance variable is set to real UserSerializationCacheWorker task queues by `OrganizationStatusSpec`. This bypasses the `Resque.peek @queue, 0, queue_size` statement in subsequential calls to `jobs` method and always return the real UserSerializationCacheWorker task queues instead of empty array. And the real queue happens to have tasks with same object id as `CacheRefreshWorkerSpec`( this is because there exists a real user with id 42). This causes `already_enqueued? *args` returning `true` which in turns causes `Resque.enqueue(self, *args)` in `UserSerializationCacheWorker` not running which causes the test failure.

### Failure reproduction
Steps:

1. set object id in `CacheRefreshWorkerSpec` equal to user_id in `OrganizationStatusSpec`
2. run full test
3. if `OrganizationStatusSpec` is run before `CacheRefreshWorkerSpec`, the failure will occur

### Lessons
- The use of class instance variable can cause confusion. People might think it's instance variable.
- Method caching should be used carefully. Use it when the result is fixed ever since the first call, otherwise it might not be a good choice.

### FAQ
- Why isn't the failure consistent?
  A: because Rspec run tests in random order. When `CacheRefreshWorkerSpec`  is run before `OrganizationStatusSpec`, the test passes.
- How would one test effects the other?
  A: Even though Rspec setup&clean test environment for each test. It doesn't reset the global environment. Global variables like the `UserSerializationCacheWorker`'s state is consistent throughout the test session.