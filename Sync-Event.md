<b>ISync</b> It contain events associated with sync operations.

```java

public interface ISyncEvents {

	public void onStart(ISyncRequest syncRequest);

	public void onQueue(ISyncRequest syncRequest);

	public void onFinish(ISyncRequest syncRequest);

	public void onTerminate(ISyncRequest syncRequest);
}
```

###### 1. On Start  - onStart()
This method is called then a Sync is started. In this you can initialize resources related to Sync. Once OnStart has finished, Connect will call OnQueue.


###### 2. On Queue - onQueue()
This method is called then the Sync request is added to the Queue.


###### 3. On Finish - onFinish()
This method is called then Sync request completes its all synchronization data with web service.


###### 4. On Terminate - onTerminate()
This method is called if there is any error/exception while synchronizing data with web service.