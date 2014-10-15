Sync Descriptor is the one which define synchronization of data through service.

```xml

<sync-descriptor>
            
		<!-- Mandatory Field -->
	<property name="name">name_of_sync_handler</property>
			
		<!-- Optional Field -->
	<property name="sync_interval">sync_interval_in_millisecond</property>
     				
		<!-- Optional Field -->
			<!-- Default: SCREEN -->
	<property name="type">INTERVAL|SCREEN|INTERVAL-SCREEN</property>
			
	<!-- Service Descriptors -->
		<!-- Service Descriptor -->
	<service-descriptors>
     		    
	    <service-descriptor>name_of_service_descriptor.name_of_api</service-descriptor>
     		    
	</service-descriptors>

</sync-descriptor>

```

<p>
<b>Example</b>: SyncDescriptor.si.xml file of siminov connect template.

```xml
<sync-descriptor>
	<property name="name">SYNC-LIQUORS</property>
	<property name="interval">5000</property>
	
	<service-descriptors>
	    <service-descriptor>SIMINOV-CONNECT-LIQUORS-SERVICE.GET-LIQUORS</service-descriptor>
	</service-descriptors>
</sync-descriptor>

```

> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - Get Properties - getProperties(): It will return all properties associated with Application Descriptor.
> - Get Property - getProperty(Name of Property): It will return property value associated with property name provided.
> - Contains Property - containsProperty(Name of Property): It will return TRUE/FALSE whether property exists or not.
> - Add Property - addProperty(Name of Property, Value of Property ): It will add new property to the  collection of Application Descriptor properties.
> - Remove Property - removeProperty(Name of Property): It will remove property from Application Descriptor properties based on name provided.



## Sync Descriptor Elements

- _**name**_*: Name of Sync Descriptor. It is mandatory property.

- _**sync_interval**_*: Sync Interval related to Sync. It is optional property.

- _**type**_*: INTERVAL|SCREEN|INTERVAL-SCREEN. Type of Sync. It is optional property.

- _**Services**_*: Name of services include under the Sync Descriptor.


> <b>Note</b>:
> - Name of the service descriptor.
> - Name of the API needed for sync in Service Descriptor.
> - Put (dot). between service name and api name.


***

![Application Data Folder Based On Name Defined] (https://raw.githubusercontent.com/Siminov/android-connect/doc-resources/github-wiki-resources/siminov_connect_template_sync_path_example.png?token=3754038__eyJzY29wZSI6IlJhd0Jsb2I6U2ltaW5vdi9hbmRyb2lkLWNvbm5lY3QvZG9jLXJlc291cmNlcy9naXRodWItd2lraS1yZXNvdXJjZXMvc2ltaW5vdl9jb25uZWN0X3RlbXBsYXRlX3N5bmNfcGF0aF9leGFtcGxlLnBuZyIsImV4cGlyZXMiOjE0MTM5OTQzMzV9--edb895d387d859f429a6396019f59c0fee0088ab "ApplicationDescriptor.si.xml file path")

***


