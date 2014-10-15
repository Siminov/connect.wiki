Service is a client-side communication component that process and handles any web service request. It performs long running operations in the background. A Service is a group of Requests which deals on one particular web service.

<p>
An application usually consists of multiple services that are loosely bound to each other. Typically, a service in an application is specified to perform a given task for a specific web service. Each service can start another service in order to perform different action. 

<p>
There are several callback methods that an service might receive, due to a change in its state-whether the framework is creating it, stopping it, resuming it, or destroying it-and each callback provides you the opportunity to perform specific work that's appropriate to that state change. For instance, when stopped, your service should release any large objects, such as network or database connections. 

<p>
When the service resumes, you can re-acquire the necessary resources and resume services that were interrupted. These state transitions are all part of the service lifecycle.

<p>
Lets discuss the basics of how to build and use a service, including a complete discussion of how the service lifecycle works, so you can properly manage the transition between various service states.

## Creating a Service
To create a service, you must create a subclass of Service (or an existing subclass of it). In your subclass, you need to implement callback methods that the 	framework calls when the service transitions between various states of its lifecycle, such as when the service is being started, stopped, resumed, or destroyed. 

<p>
The two most important callback methods are:

###### 1. <b>On Start - (onStart)</b>: 
This is the first method to be called when a service is created. 

* Initializing variables
* Binding static data to service
* Binding related screen to service

<p>
Once OnStart has finished, Connect will call OnServiceQueue if Service is in ASYNC mode else OnServiceRequestInvoke.

###### 2. <b>On Request Finish - onRequestFinish(ConnectionResponse)</b>: 
This method is called after Web Service API is executed.

<p>
There are several other lifecycle callback methods that you should use in order to handle service transition change. All of the lifecycle callback methods are discussed later, in the section about Managing the Service Lifecycle.


## Creating Service Descriptor
Using Service Descriptor you can describe the structure of your RESTful Web Service API. To declare your service descriptor, you have to create a service descriptor file in your application assets folder and add the same in your application descriptor too.

```xml
<service-descriptors>
	
		<!-- Service Descriptor -->
	<service-descriptor>full_path_of_service_descriptor</service-descriptor>

</service-descriptors>
```

<p>
See the service descriptor element reference in \textbf{Configuration} section for more information about declaring your service.


## Starting a Service
You can start your service by creating its instance, and calling invoke() API. You can also pass additional resources to your service by using below Resource APIs:

* <b>addResource(key_of_your_resource, your_resource)</b>: 
Using this API you can add additional resources to your service.

* <b>containResource(key_of_your_resource)</b>: Using this API you can check whether resource exists with service or not.

```java

LiquorBrand liquorBrand = new LiquorBrand();
liquorBrand.addResource(key_of_your_resource, your_resource);
liquorBrand.invoke();

```

## Shutting down a service
You can shut down a service by calling its terminate() method.

> <b>Note</b>
> In most cases, you should not explicitly finish a service using these methods. As discussed in the following section about the service lifecycle, the framework manages the life of a service for you, so you do not need to terminate your own service. Calling these methods could adversely affect the expected user experience and should only be used when you absolutely do not want the user to return to this instance of the service.


## Types of service execution
In service descriptor you can define the mode of service execution. Service execute in two ways:


```xml
<service-descriptor>
	<requests>
		<request>
			<property name="mode">SYNC|ASYNC</property>
		</request>
	</requests>
</service-descriptor>
```


* <b>Foreground Service</b>:
A foreground service is a service that's considered to be something the user is actively aware of and thus not a candidate for the system to kill when low on memory. A foreground service must provide a notification for the status bar, which is placed under the "Ongoing" heading, which means that the notification cannot be dismissed unless the service is either stopped or removed from the foreground.

<p>
<b>Example</b>:
For example, a music player that plays music from a service should be set to run in the foreground, because the user is explicitly aware of its operation. The notification in the status bar might indicate the current song and allow the user to launch an service to interact with the music player.

<p>
To request that your service run in the foreground, you have to configure your service descriptor mode property to SYNC, default this property value is SYNC only.

* <b>Background Service</b>: 
A background service is one which runs without user interaction, it provide a straightforward structure for running an operation on a single background thread. This allows to handle long-running operations without affecting your user interface's responsiveness. Also it is not affected by most user interface lifecycle events, so it continues to run in circumstances that would shut down an ASYNC Service.

<p>
To request that your service run in the background, you have to configure your service descriptor mode property to ASYNC.


## Managing the Service lifecycle
Services are a fundamental building block of Connect Framework and they can exist in a number of different states. The service lifecycle begins with instantiation and ends with destruction, and includes many states in between. When a service changes state, the appropriate lifecycle event method is called, notifing the service of the implending state change and allowing it to execute code in order to adapt to that change. 

<p>
Within the lifecycle callback methods, you can declare how your service behaves when their is any event on the service. 

###### Overview
Services are an unusual programming concept specific to Siminov Connect. The service lifecycle is implemented as a collection of methods the application calls throughout the lifecycle of an service. These methods allow developers to implement the functionality that is necessary to satisfy the state and resource management requirements of their applications.

<p>
It is extremely important for the application developer to analyze the requirements of each service to determine which methods exposed by the service lifecycle need to be implemented. Failure to do this can result in application instability, inconsistant data.

###### Lifecycle
The Service lifecycle comprises a collection of methods exposed within the Service class that provide the developer with a resource management framework. This framework allows developers to meet the unique state management requirements of each service within an application and properly handle resource management.

<p> 
<b>Service States</b>: Service states can be broken into 4 main group as follows:

* <b>Active or Running</b>: Services are considered action or running if they are executing or processing.
* <b>Paused</b>: When the device goes to sleep, or there is no network communication, the service is considered paused. Paused services are still alive, that is, they maintain all state and member information, and remain attached to the application.
* <b>Stopped</b>: Service are considered stopped when they finish there process or are terminated.
* <b>Resume</b>: It is possible for a service that is anywhere from paused to stopped in the lifecycle to be removed from memory by application.

![Service Lifecycle] (https://raw.githubusercontent.com/Siminov/android-connect/doc-resources/github-wiki-resources/service_lifecycle.png?token=3754038__eyJzY29wZSI6IlJhd0Jsb2I6U2ltaW5vdi9hbmRyb2lkLWNvbm5lY3QvZG9jLXJlc291cmNlcy9naXRodWItd2lraS1yZXNvdXJjZXMvc2VydmljZV9saWZlY3ljbGUucG5nIiwiZXhwaXJlcyI6MTQxMzk4ODY2N30%3D--b0add1d85d34e5ad53b1fe24bcd8be5956c8bca9)


<b>Lifecycle Methods</b>: As a developer, you can handle state changes by overriding these methods within a service. It's important to note, however, that all lifecycle methods may be called on the UI thread/Non UI thread and may block the OS from performing the next piece of UI work, such as hiding the current screen, displaying a new screen, etc. As such, code in these methods should be as brief as possible to make an application feel well performing. Any long-running tasks should be executed in ASYNC Service mode.


* <b>On Start - onStart()</b>: 
This is the first method to be called when a service is created.

<p>
OnStart is always overridden to perform any startup initializations that may be required by a Service such as:

1. Initializing variables
2. Binding static data to service
3. Binding related screen to service

<p>
Once OnStart has finished, Connect will call OnServiceQueue if Service is in ASYNC mode else OnServiceRequestInvoke.

* <b>On Queue - onQueue()</b>: This method is called when the service is put in the queue for the execution

* <b>On Queue - onPause()</b>: This method is called when there is no network. Services should override this method if they need to:

1. Commit unsaved changes to persistent data
2. Destroy or clean up other objects consuming resources
3. Display any relevant alerts or dialogs


* <b>On Resume - onResume()</b>: The Connect calls this method when the Service is ready to start executing. Services should override this method to perform tasks such as:

1. Display any relevant alerts or dialogs
2. Wire up external event handlers
3. Listening for GPS updates


* <b>On Finish - onFinish()</b>: This is the final method that is called on a Service instance before itâ€™s destroyed and completely removed from memory. There will be no lifecycle methods called after the Service has been destroyed.

* <b>On Request Invoke - onRequestInvoke(ConnectionRequest)</b>: This method is called before Service calls Web Service API.


* <b>On Request Finish - onRequestFinish(ConnectionResponse)</b>: This method is called after Web Service API is executed.


* <b>On Terminate - onTerminate(SiminovException)</b>: This method is called when there is any exception while executing the service. Once this is called the service will be terminated and release from the memory.


## Request
Basically a service is a group of Requests, each request represent a HTTP method or a action to be performed on the identified resource.
 
<p>
<b>HTTP Method</b>: HTTP defines methods to indicate the desired action to be performed on the identified resource. Below are the methods defined in HTTP/1.1 specification:

* <b>GET</b>: It is used for retrieving data. 

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">GET</property>
		</request>
	</requests>
</service-descriptor>

```

* <b>HEAD</b>: It is used to retrieve meta-information written in response headers, without having to transport the entire content.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">HEAD</property>
		</request>
	</requests>
</service-descriptor>

```

* <b>POST</b>: It is used to request the server accept the entity enclosed in the request as a new subordinate of the web resource identified by the URI.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">POST</property>
		</request>
	</requests>
</service-descriptor>
```

* <b>PUT</b>: It is used to request the enclosed entity be stored under the supplied URI.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">PUT</property>
		</request>
	</requests>
</service-descriptor>
```

* <b>DELETE</b>: Delete the specified resource.

```xml

<service-descriptor>
	<requests>
		<request>
			<property name="type">DELETE</property>
		</request>
	</requests>
</service-descriptor>
```

*<b>TRACE</b>: Echoes back the received request so that a client can see what (if any) changes or additions have been made by intermediate servers.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">TRACE</property>
		</request>
	</requests>
</service-descriptor>
```

* <b>OPTIONS</b>: Returns the HTTP methods that the server supports for the specified URL.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">OPTIONS</property>
		</request>
	</requests>
</service-descriptor>

```

* <b>CONNECT</b>: Converts the request connection to a transparent TCP/IP tunnel, usually to facilitate SSL-encrypted communication (HTTPS) through an unencrypted HTTP proxy.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">CONNECT</property>
		</request>
	</requests>
</service-descriptor>
```


* <b>CONNECT</b>: Converts the request connection to a transparent TCP/IP tunnel, usually to facilitate SSL-encrypted communication (HTTPS) through an unencrypted HTTP proxy.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">CONNECT</property>
		</request>
	</requests>
</service-descriptor>
```

* <b>Patch</b>: Is used to apply partial modifications to a resource.

```xml
<service-descriptor>
	<requests>
		<request>
			<property name="type">PATCH</property>
		</request>
	</requests>
</service-descriptor>
```


## Referring Resources
When you are creating Service Descriptor, there will be scenarios where you want to refer resources at a run time. By below ways you can refer resources from descriptor at run time.

* <b>Resource {@resource KEY_OF_RESOURCE}</b>: 
Passing resource as a parameter to request itself.

```xml
<request>

	<property name="name">DELETE-LIQUOR</property>
	<property name="type">DELETE</property>
	<property name="api">delete-liquor</property>
	<property name="handler">siminov.connect.template.services.DeleteLiquor</property>
	<property name="mode">ASYNC</property>

	<header-parameters>
		<header-parameter name="Accept">application/xml</header-parameter>
		<header-parameter name="Content-Type">application/xml</header-parameter>
		<header-parameter name="name">{@resource LIQUOR_NAME}</header-parameter>
	</header-parameters>

</request>



Liquor liquor = new Liquor();
liquor.addResource('LIQUOR_NAME', name_of_liquor);
```

* <b>Reference {@refer REFERENCE_RESOURCE_FULL_PATH-PARAMETER_TO_REFERENCE_RESOURCE}: 
Call refered resource location to get value for property. 

```xml
<request>

	<property name="name">DELETE-LIQUOR</property>
	<property name="type">DELETE</property>
	<property name="api">delete-liquor</property>
	<property name="handler">siminov.connect.template.services.DeleteLiquor</property>
	<property name="mode">ASYNC</property>

	<header-parameters>
		<header-parameter name="Accept">application/xml</header-parameter>
		<header-parameter name="Content-Type">application/xml</header-parameter>
		<header-parameter name="name">{@refer siminov.connect.template.Refer.getLiquorName}</header-parameter>
	</header-parameters>

</request>

```

* <b>Self Reference Resource {@self NAME_OF_PROPERTY_CONTAINED_WITHIN}</b>: 
Get self reference resource from service descriptor itself.

```xml
<request>

	<property name="name">DELETE-LIQUOR</property>
	<property name="type">DELETE</property>
	<property name="api">delete-liquor</property>
	<property name="handler">siminov.connect.template.services.DeleteLiquor</property>
	<property name="mode">ASYNC</property>

	<header-parameters>
		<header-parameter name="Accept">application/xml</header-parameter>
		<header-parameter name="Content-Type">application/xml</header-parameter>
		<header-parameter name="name">{@self name}</header-parameter>
	</header-parameters>

</request>

```

