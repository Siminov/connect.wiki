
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