# Initialization

### step 1.
BuzCartSdk is a singleton that needs to be initialized once.<br>
Init the sdk once when you start your activity (for example in the onCreate function) like this;

```java
    BuzCartSdk buzCartSdk = BuzCartSdk.getInstance(getApplicationContext(),"http://10.0.0.14:3000");
```

as url use the url supplied by Intraposition.

### step 2.

Depending on the API you should first register with the appropriate register function before <br> you 
can use the rest of the functions.
