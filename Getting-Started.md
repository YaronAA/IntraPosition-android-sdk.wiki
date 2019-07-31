# Initialization

### step 1.
BuzCartSdk is a singleton that needs to be initialized once.<br>
Init the sdk once when you start your activity (for example in the onCreate function) like this;

```java
   buzCartSdk.getInstabce().init(getApplicationContext(),"http://10.0.0.14:3000");
```

as url use the url supplied by Intraposition.

### step 2.

depending on the API functions you will need you should first register with the API before <br>1. you 
can use the reset of the functions.
