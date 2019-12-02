## Product Directory API functions

**Interfaces**
--------------
**BuzCartCallback** is a template interface:

```java
public interface BuzCartCallback<T> {

    void onResponse(T response);

    void onFailure(String response);

}
```
**Functions**
-------------
**_1. register_**
```java
void registerPdt(String tagId, 
                 String userName, 
                 String password ,
                 final BuzCartCallback<PdtUserRegisterResponse> cb)
```
***Description:*** This function registers the user with IntraPosition Product Directory API.
 *Must be used first* to enable all 
other API functions (you will get "unauthorized" response if you don't). 

 input param | meaning
------------ | -------------
tagId | the tag Id e.g. buzcart-T001
username | user name supplied by intraPosition
password | password supplied by intraPosition
cb  | a BuzCartCallback<<PdtUserRegisterResponse>> function

**PdtUserRegisterResponse** is a class representing a parsed registration response. 
It has the following fields together with getters and setters:
   
   tagStatus (String)

   storeId (String)

   success (boolean) 

   message (String) 

***

**_2. Product Update_**
```java
void pdtUpdateProduct(String productId, 
                      String operationType,
                      String policy, 
                      String freeText,
                      final BuzCartCallback<PdtProductUpdateResponse> cb)
```
***Description:*** This function is used for updating (either add or delete) a product in the product directory.  

 input param | meaning
------------ | -------------
productId | product ID (usually upc)
operationType | can be either "add" to add a product or "delete" to delete a product from the product directory
policy | relevant only to operationType="delete".<br>Policy defines which appearances of the products to delete. Options are:<br>"all" - remove all locations of the given productId<br>"closest" (default) - remove the closest location (if distance < 2m) of the given productId<br>"delink" - remove the location which was linked with the given labelId (assuming such labelId was added using "freeText" field). This policy ignores current tag location.
freeText | Optional, **must** be a Json stringified object
cb  | a BuzCartCallbac<<PdtProductUpdateResponse>> function

**PdtProductUpdateResponse** is class representing a parsed pdtProductUpdateResponse:

   desc (String)

   tagStatus (String)

   success (boolean) 

   message (String) 


