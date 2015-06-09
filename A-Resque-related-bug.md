Recently I encountered an issue when running our product's rspec tests. The issue is: occasionally one test would fail when running full rspec tests.

The failed test is `cache_refresh_worker_spec.rb`, the relevant code is:
```ruby
let(:object) { double id: 42 }
before do
  allow(CacheRefreshWorker).to receive(:event_ids).and_return([object.id])
  allow(User).to receive(:all) { [object] }
  allow(Resque).to receive :enqueue
  allow(Resque).to receive(:peek).and_return []
  allow(Resque).to receive(:size).and_return 0
end

[EventSerializationCacheWorker, UserSerializationCacheWorker].each do |worker|
  context 'job has not been queued up' do
    it 'adds the job to the queue' do
      expect(Resque).to receive(:enqueue).with(worker, object.id)
      CacheRefreshWorker.perform
    end
  end
end
```


### Reproduce the bug
After playing around, I found a way to 100% reproduce the bug
Steps:
1. set object id in `CacheRefreshWorkerSpec` equal to user_id in `OrganizationStatusSpec`
2. run full test
3. if OrganizationStatusSpec is run before CacheRefreshWorkerSpec, the bug will occur

### Observations
It means `OrganizationStatusSpec` effects the Resque task queue `user_serialization_caches` which `CacheRefreshWorker` uses to determine whether to call `Resque.enqueue` or not. But how?

Conclusion
The root cause is the `jobs` method in `BaseWorker` module.
```ruby
def jobs
  @jobs ||= Resque.peek @queue, 0, queue_size
end
```
it's set by `OrganizationStatusSpec`, and only one instance exist which is initialised by Resque, so Resque.peek is not taking effect