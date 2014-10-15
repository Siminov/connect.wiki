It allows app to automatically checks for updates in the background, using battery and your data plan. 

<p>
You can customise how often it does these checks by adjusting the Refresh Interval. If you don't framework to update regularly, you should set this value to zero to conserve both your battery and your data use.

> <b>Note</b>
> All sync request will execute in a different thread. 

## Creating Sync Request
To create a sync request, you must create an instance of Sync Request. Once you create an instance you have to provide it to Sync Handler.

```java
ISyncRequest syncRequest = new SyncRequest();
syncRequest.setName(name_of_your_sync_request);
syncRequest.addResource(key_of_your_resource, resource);

SyncHandler syncHandler = SyncHandler.getInstance();
syncHandler.handle(syncRequest);

```