Library Descriptor is the which defines the properties of library.

```xml

                 <!-- Design Of LibraryDescriptor.si.xml -->

    <library-descriptor>

        <!-- General Properties Of Library -->
            <!-- Mandatory Field -->
        <property name="name">name_of_library</property>
	
            <!-- Optional Field -->
        <property name="description">description_of_library</property>

	
        <!-- Database Mappings Needed Under This Library Descriptor -->
            <!-- Optional Field -->
		
            <!-- Database Mapping Descriptors -->
        <database-mapping-descriptors>
            <database-mapping-descriptor>name_of_database_descriptor.full_path_of_database_mapping_descriptor_file</database-mapping-descriptor>
        </database-mapping-descriptors>
	 
	
        <!-- Service Descriptors -->
            <!-- Optional Field -->
		
            <!-- Service Descriptor -->
        <service-descriptors>
            <service-descriptor>full_path_of_service-descriptor_file</service-descriptor>
        </service-descriptors>
	
	
        <!-- Sync Descriptors -->
            <!-- Optional Field -->
		
            <!-- Sync Descriptor -->
        <sync-descriptors>
            <sync-descriptor>full_path_of_sync_descriptor_file</sync-descriptor>
        </sync-descriptors>
	
    </library-descriptor>

```


```xml

               <!-- Android Sample: Library Descriptor -->

    <library-descriptor>

        <property name="name">SIMINOV CORE LIBRARY SAMPLE</property>
        <property name="description">Siminov Core Library Sample</property>

        <database-mapping-descriptors>
            <database-mapping-descriptor>SIMINOV-CORE-SAMPLE.Credential.si.xml</database-mapping-descriptor>
        </database-mapping-descriptors>
	 
    </library-descriptor>

```


```xml
 
                <!-- iOS Sample: Library Descriptor -->

    <library-descriptor>

        <property name="name">SIMINOV CORE LIBRARY SAMPLE</property>
        <property name="description">Siminov Core Library Sample</property>

        <database-mapping-descriptors>
            <database-mapping-descriptor>SIMINOV-CORE-SAMPLE.Credential.si.xml</database-mapping-descriptor>
        </database-mapping-descriptors>
	  
    </library-descriptor>

```

```xml

                 <!-- Windows Sample: Library Descriptor -->

    <library-descriptor>

        <property name="name">SIMINOV CORE LIBRARY SAMPLE</property>
        <property name="description">Siminov Core Library Sample</property>

        <database-mapping-descriptors>
            <database-mapping-descriptor>SIMINOV-CORE-SAMPLE.Credential.si.xml</database-mapping-descriptor>
        </database-mapping-descriptors>
	  
    </library-descriptor>

```



> **Note**: Application Developer can provide their own properties also, and by using following API's they can use properties.
>
> - Get Properties - getProperties(): It will return all properties associated with Application Descriptor.
>
> - Get Property - getProperty(Name of Property): It will return property value associated with property name provided.
>
> - Contains Property - containsProperty(Name of Property): It will return TRUE/FALSE whether property exists or not.
> - Add Property - addProperty(Name of Property, Value of Property ): It will add new property to the  collection of Application Descriptor properties.
> - Remove Property - removeProperty(Name of Property): It will remove property from Application Descriptor properties based on name provided.



## Library Descriptor Elements

###### 1. General properties about library descriptor

- _**name**_*: Name of library. It is mandatory field.

- _**descriptor**_: Description of library. It is optional field.

###### 2. Database mapping descriptor paths needed under this database descriptor.

> <b>Note</b>
> - Provide full database mapping descriptor file path if you have used xml format to define ORM.
> - Provide full class path of database mapping descriptor POJO class if you have used annotation to define ORM.

###### 3. Service descriptor paths needed under the library
- Provide full service descriptor file path.	

###### 4. Sync descriptor paths needed under the library
- Provide full sync descriptor file path.

###### 5. Important points about library descriptor
> <b>Note</b>
> - Library descriptor file name should be same as LibraryDescriptor.si.xml.
> - It should always be in root package specified in DatabaseDescriptor.si.xml file.





## Example: Siminov Connect Sample Application - Library Descriptor

***

![Application Data Folder Based On Name Defined] (https://raw.githubusercontent.com/Siminov/android-connect/doc-resources/github-wiki-resources/siminov_connect_library_sample_path_example.png?token=3754038__eyJzY29wZSI6IlJhd0Jsb2I6U2ltaW5vdi9hbmRyb2lkLWNvbm5lY3QvZG9jLXJlc291cmNlcy9naXRodWItd2lraS1yZXNvdXJjZXMvc2ltaW5vdl9saWJyYXJ5X3RlbXBsYXRlX3BhdGhfZXhhbXBsZS5wbmciLCJleHBpcmVzIjoxNDEzOTk0OTY1fQ%3D%3D--dd68b41710352853b972ce62ee5c8a072bfefbc5 "ApplicationDescriptor.si.xml file path")

***
