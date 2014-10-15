Application Descriptor is the one which connects application to Siminov framework. It provide basic information about application, which defines the behaviour of application.

```xml
				<!-- Design Of ApplicationDescriptor.si.xml -->

<siminov>
    
	<!-- General Application Description Properties -->
	
		<!-- Mandatory Field -->
	<property name="name">application_name</property>	
	
		<!-- Optional Field -->
	<property name="description">application_description</property>
	
		<!-- Mandatory Field (Default is 0.0) -->
	<property name="version">application_version</property>


	
	<!-- Database Descriptors Used By Application (zero-to-many) -->	
		<!-- Optional Fields -->
	<database-descriptors>
		<database-descriptor>full_path_of_database_descriptor_file</database-descriptor>
	</database-descriptors>
		

   	<!-- Service Descriptors -->
    <service-descriptors>
  		
  			<!-- Service Descriptor -->
        <service-descriptor>full_path_of_service_descriptor</service-descriptor>
    
    </service-descriptors>

    
	
    <!-- Sync Descriptors -->
    	<!-- Sync Descriptor -->
    <sync-descriptors>
        
		<sync-descriptor>full_path_of_sync_descriptor</sync-descriptor>
        
    </sync-descriptors>
    

    <!-- Notification Descriptor -->
    <notification-descriptor>
        
        	<!-- Optional Field -->
        <property name="name_of_property">value_of_property</property>

    </notification-descriptor>
    
		
	
	<!-- Library Descriptors Used By Application (zero-to-many) -->
		<!-- Optional Fields -->
	<library-descriptors>
	 	<library-descriptor>full_path_of_library_descriptor_file</library-descriptor>   
	</librar-descriptors>
	
		
	<!-- Event Handlers Implemented By Application (zero-to-many) -->
	
		<!-- Optional Fields -->
	<event-handlers>
		<event-handler>full_class_path_of_event_handler_(ISiminovHandler/IDatabaseHandler)</event-handler>
	</event-handlers>

</siminov>

```

<p>
<b>Example</b>: ApplicationDescriptor.si.xml file of siminov connect template application.

```xml
								<!-- Example: ApplicationDescriptor.si.xml Of Siminov Connect Tempalte -->

<siminov>

	<property name="name">SIMINOV CONNECT TEMPLATE</property>	
	<property name="description">Siminov Connect Template Application</property>
	<property name="version">0.9</property>

	<!-- Database Descriptors -->
	<database-descriptors>
		<database-descriptor>DatabaseDescriptor.si.xml</database-descriptor>
	</database-descriptors>

	
	<!-- Service Descriptors -->
	<service-descriptors>
	    <service-descriptor>Liquor-Services/Liquors.si.xml</service-descriptor>
	    <service-descriptor>Liquor-Services/LiquorBrands.si.xml</service-descriptor>
	    <service-descriptor>Liquor-Services/NotificationService.si.xml</service-descriptor>
	</service-descriptors>
	
	
	<!-- Sync Descriptors -->
	<syn-descriptors>
	    <sync-descriptor>Liquor-Sync/Liquors.si.xml</sync-descriptor>
	    <sync-descriptor>Liquor-Sync/LiquorBrands.si.xml</sync-descriptor>
	</syn-descriptors>
	

    <!-- Notification Descriptor -->
    <notification-descriptor>
        <property name="sender_id">251333150904</property>
    </notification-descriptor>

    
		
	<!-- Event Handlers -->
	<event-handlers>
	    <event-handler>siminov.connect.template.events.SiminovEventHandler</event-handler>
	    <event-handler>siminov.connect.template.events.DatabaseEventHandler</event-handler>
   	    <event-handler>siminov.connect.template.events.NotificationEventHandler</event-handler>
	</event-handlers>

</siminov>


```
