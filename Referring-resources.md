When you are creating Service Descriptor, there will be scenarios where you want to refer resources at a run time. By below ways you can refer resources from descriptor at run time.

- **Resource {@resource KEY_OF_RESOURCE}**: 
Passing resource as a parameter to request itself.

```xml

             <!-- Android Sample: Passing resource as a parameter -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">siminov.connect.sample.services.DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
                <header-parameter name="Accept">application/xml</header-parameter>
                <header-parameter name="Content-Type">application/xml</header-parameter>
                <header-parameter name="name">{@resource BOOK_TITLE}</header-parameter>
        </header-parameters>

    </request>

    Book book = new Book();
    book.addResource('BOOK_TITLE', name_of_book);
```


```xml
     
                 <!-- iOS Sample: Passing resource as a parameter -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@resource BOOK_TITLE}</header-parameter>
        </header-parameters>

    </request>

    Book *book = [[Book alloc] init];
    [book addResource:@"BOOK_TITLE" value:name_of_book];
```


```xml
     
                 <!-- Windows Sample: Passing resource as a parameter -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">Siminov.Connect.Sample.Services.DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@resource BOOK_TITLE}</header-parameter>
        </header-parameters>

    </request>

    Book book = new Book();
    book.AddResource('BOOK_TITLE', name_of_book);
```

- **Reference {@refer REFERENCE_RESOURCE_FULL_PATH-PARAMETER_TO_REFERENCE_RESOURCE}**: 
Call refered resource location to get value for property. 

```xml
 
               <!-- Android Sample: Referring resource location -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">siminov.connect.sample.services.DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@refer siminov.connect.sample.Refer.getTitle}</header-parameter>
        </header-parameters>

    </request>

```


```xml
 
               <!-- iOS Sample: Referring resource location -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@refer Refer.getTitle}</header-parameter>
        </header-parameters>

    </request>

```


```xml
 
               <!-- Windows Sample: Referring resource location -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">Siminov.Connect.Sample.Services.DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@refer Siminov.Connect.Sample.Refer.getTitle}</header-parameter>
        </header-parameters>

    </request>

```


- **Self Reference Resource {@self NAME_OF_PROPERTY_CONTAINED_WITHIN}**: 
Get self reference resource from service descriptor itself.

```xml

           <!-- Android Sample: Self referring resource -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">siminov.connect.sample.services.DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@self name}</header-parameter>
        </header-parameters>

    </request>

```


```xml

           <!-- iOS Sample: Self referring resource -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@self name}</header-parameter>
        </header-parameters>

    </request>

```



```xml

           <!-- Windows Sample: Self referring resource -->
    <request>

        <property name="name">DELETE-BOOK</property>
        <property name="type">DELETE</property>
        <property name="api">delete-book</property>
        <property name="handler">Siminov.Connect.Sample.Services.DeleteBook</property>
        <property name="mode">ASYNC</property>

        <header-parameters>
            <header-parameter name="Accept">application/xml</header-parameter>
            <header-parameter name="Content-Type">application/xml</header-parameter>
            <header-parameter name="name">{@self name}</header-parameter>
        </header-parameters>

    </request>

```
