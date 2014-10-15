This is a general exception, which is thrown through basic Siminov API, if any exception occur while performing any tasks.

```java
public class SiminovException extends Exception {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
	public void setMethodName(String methodName) { }

	public String getMessage() { }
        public void setMessage(String message) { }

}
```