It exposes APIs to Get and Set service exception information


```java
public class ServiceException extends SiminovException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```