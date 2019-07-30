# Function Reference
## Picking API functions
```java
void register(String tagId, 
              String userName, 
              String password,
              String apiId,
              final BuzCartCallback<UserRegisterResponse> cb)
```

***Description:*** This function registers the user with Intraposition and *must be used first* to enable all 
other api functions

 input param | meaning
------------ | -------------
tagId | the tag Id e.g. buzcart-T78
username | user name supplied by intraposition
password | password supplied by intraposition
apiid  | supplied by intraposition
cb  | a callback function

```java
void unregister(final BuzCartCallback<BaseResponse> cb)
```
***Description:*** unregisters a user with Intraposition
