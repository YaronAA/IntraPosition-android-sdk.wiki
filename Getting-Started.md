# Initialization

BuzCartSdk is a singleton that needs to be initialized once.<br>
Init the sdk once when you start your activity (for example in the onCreate function) like this;

```java
    BuzCartSdk buzCartSdk = BuzCartSdk.getInstance(getApplicationContext(),"http://10.0.0.14:3000");
```

as url use the url supplied by Intraposition.

# Function Reference
The BuzCart by IntraPosition SDK contains functions corresponding to two different APIs: the picking API and the Product Directory API.
It is important to note that in order to use the functions of each api one has to register first, either with 
register (for Picking API) or registerPdt (for Product Directory API). 


***
1. [BuzCart Picking](https://github.com/YaronAA/IntraPosition-android-sdk/wiki/Picking-API)    
2. [BuzCart Product Directory](https://github.com/YaronAA/IntraPosition-android-sdk/wiki/Products-Directory-API) 

