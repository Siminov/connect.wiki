<b>INotification</b> It contain events associated with notification.

```java

public interface INotificationEvents {

	public void onRegistration(IRegistration registration);

	public void onUnregistration(IRegistration registration);

	public void onNotification(IMessage message);
	
	public void onError(NotificationException notificationException);
}

```

###### 1. On Registration  - onRegistration()
This is the first method to be called when application is successfully registered with push notification platform service.


###### 2. On Unregistration - onUnregistration()
This method is called when application get unregistered on the push notification platform.


###### 3. On Notification - onNotification()
This method is called when application gets any message/notification from server.


###### 4. On Error - onError()
This method is called if there is any error in process of registration/notification.


###### 4. On Terminate - onTerminate()
This method is called if there is any error/exception while synchronizing data with web service.