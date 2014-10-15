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
