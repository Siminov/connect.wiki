Every application when it starts they need to first initialize Siminov. They can do this by invoking initialize method of <i>siminov.connect.Siminov</i> class by passing <b>Application-Context</b> object as parameter to method.


There are two ways to initialize siminov.

## _**Initializing siminov by extending application class**_

```java
public class ApplicationSiminov extends Application {

	public void onCreate() { 
		super.onCreate();

		initializeSiminov();
	}
	
	private void initializeSiminov() {
		
                IInitializer initializer = siminov.connect.Siminov.initialize();
                initializer.addParameter(this);

                initializer.start();
	}
}
```

> <b>Note</b>
> - Android provides support in every application to create an application wide class. The base class for this is the <i>android.app.Application<i/> class.


## _**Initializing siminov by extending activity class**_

```java
public class HomeActivity extends Activity {
	
	public void onCreate(Bundle savedInstanceState) {
		initializeSiminov();
	}

	private void initializeSiminov() {
                IInitializer initializer = siminov.connect.Siminov.initialize();
                initializer.addParameter(getApplicationContext());

                initializer.start();
	}
}
```

> <b>Note</b>
> - If you are initializing siminov from activity sub class then you should pass application context not the activity context. See above example.

- _**Important points about Initializing Siminov**_

> <b>Note</b>
> - Application should call <i>siminov.connect.Siminov</i> initialize only once in the life time of application.
> - Once siminov initialize it can not be re initialized.


## IInitializer Interface
siminov.connect.Siminov.initialize() API returns IInitializer interface implemented class through which we can pass parameters needed by Siminov Framework to work functionally.


```java

public interface IInitializer {

	public void addParameter(Object object);
	
	public void start();
	
}

```

## Steps Performed While Initializing Siminov
#### 1. Database Creation
Siminov provides <b>Initialization Layer</b> which handles the creation of databases required by application. Siminov follows below steps to create databases required by application.

- Step 1: Then application invokes initialize method, it checks whether database exists or not.
- Step 2: If application database does not exists, siminov will create database required by the application.
- Step 3: If application database exists, then it will read all descriptors defined by application based on load initially property defined in ApplicationDescriptor.si.xml file.

#### 2. Initialize Resource Manager Layer
Any resource created by siminov framework is places in resource layer of siminov. You can use API's provided by Resources class to get required object.

```java
public class ResourceManager {

	public ApplicationDescriptor getApplicationDescriptor();
	
	public void SetApplicationDescriptor(final ApplicationDescriptor applicationDescriptor);
	
	public ServiceDescriptor RequiredServiceDescriptorBasedOnPath(final String serviceDescriptorPath);
	
	public ServiceDescriptor RequiredServiceDescriptorBasedOnName(final String serviceDescriptorName);
	
	public Request requiredRequestBasedOnServiceDescriptorPath(final String serviceDescriptorPath, final String requestName); 
	
	public Request requireRequestBasedOnServiceDescriptorName(final String serviceDescriptorName, final String requestName);
	
	public INotificationEvents getNotificationEventHandler();
	
	public ISyncEvents getSyncEventHandler();
	
	public IEnumerator<SyncDescriptor> GetSyncDescriptors();
	
	public SyncDescriptor getSyncDescriptor(final String syncDescriptorName);
		
}

```