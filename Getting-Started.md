# Initialization

Init the sdk once when you start your activity (for example in the onCreate function) like this;

```java
   buzCartSdk.getInstabce().init(this,"http://10.0.0.14:3000");
```

as url use the url supplied by Intraposition.
Once intialized you can use BuzCartSdk anywhere in your code. 