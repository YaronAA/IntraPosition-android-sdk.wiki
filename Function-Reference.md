# Function Reference
The BuzCart by IntraPosition SDK contains functions corresponding to two different APIs: the picking API and the Product Directory API.
It is important to note that in order to use the functions of each api one has to register first, either with 
register (for Picking API) or registerPdt (for Product Directory API). 
# SDK intialization
```java
void init(Context context, String baseUrl)
```
***Description:*** Intializes the sdk. 
## Data Models
*TagLocation*
```java
public class TagLocation {

    private String upc;

    private double distance;

    private double[] point;
}
```

*Trigger*

A trigger is defined as a set of locations (points) and distances from these points. Once a user hits a trigger, an event is activated and the application is notified. A location can be defined explicitly, i.e. a specific coordinate in store, or as a product, by specifying its UPC, so that when a shopper is in required proximity from the product, the event is reported. 
```java
public class Trigger {

    private String triggerId;

    private TagLocation[] locations;

    private TriggerMetadata triggerMetadata;
}
```
*TriggerMetaData*
```java
public class TriggerMetadata {

    private int maxActs;

    private int timeBetweenActs;

    private int timeFromStart;
}
```
*Product*
```java
public class Product {

    private String upc;

    private int  priority;

    private String status;

    private double [] orientation;
}
```
*SortedProducts*
```java
public class SortedProducts {

    private List<Product> products;

    private List<String> unknownLocationProducts;
}
```


## Response Objects

*BaseResponse*
```java
public class BaseResponse {

    private boolean success;

    private String message;
}
```
*UserRegisterResponse*
```java
public class UserRegisterResponse extends BaseResponse {
    private String url;
}
```
*OrderUpdateResponse*
```java
public class OrderUpdateResponse extends BaseResponse {

    private SortedProducts sortedProducts;
}
```

## Picking API functions
```java
void register(String tagId, 
              String userName, 
              String password,
              String apiId,
              final BuzCartCallback<UserRegisterResponse> cb)
```

**Description:** This function registers the user with IntraPosition Picking API.
 *Must be used first* to enable all 
other api functions (you will get "unauthorized" response if you don't). 

 input param | meaning
------------ | -------------
tagId | the tag Id e.g. buzcart-T001
username | user name supplied by intraPosition
password | password supplied by intraPosition
apiid  | supplied by intraPosition
cb  | a callback function returning UserRegisterResponse object 

```java
void unregister(final BuzCartCallback<BaseResponse> cb)
```
**Description:** unregisters a user with IntraPosition
 
input param | meaning
------------ | -------------
cb | a callback function returning a BaseResponse object
```java
void updateTriggers(JsonObject triggers, final BuzCartCallback<BaseResponse> cb)
```
**Description:** Buzcart services support location-based messages. Such a message, presented to the user by the shopper/picker app, is presented when a specific condition is met by the user, where the condition is location-based. For instance, when the shopper gets within 6ft from a specific point in the store, a specific promotion is presented. Alternatively, when the user (shopper) gets within 10-ft from a specific product, a promotion for this product is presented.
The system allows to set such “triggers” per shopper, within a given shopping journey.
When a trigger is hit, the server alerts the user application and a promotion can be presented.

input param | meaning
------------ | -------------
triggers | a Triggers object (see data models)
cb | a callback function returning a BaseResponse object

```java
void triggerAck(String triggerId, final BuzCartCallback<BaseResponse> cb)
```
**Description:** Acknowledging trigger activation in order to update the time and number of activations as defined in triggers metadata.

input param | meaning
------------ | -------------
triggerId | String (e.g. "124")
cb | a callback function returning a BaseResponse object

```java
void productUpdate(String upc, 
                   String status,
                   final BuzCartCallback<OrderUpdateResponse> cb)
```
**Description:** updates the product status . 
Note: On batch picking, in case a product appears in more than one order (e.g. can of coke appears in 2 orders which are batched together), productUpdate should be called only after last item of that product was picked (since Map View will mark this item as "taken").

input param | meaning
------------ | -------------
upc | String , product upc code
status | String, product status e.g. "taken" 
cb | a callback function returning a OrderUpdateResponse object

```java
void orderUpdate(List<Product> products, 
                 int orderId,
                 final BuzCartCallback<OrderUpdateResponse> cb)
```
**Description:** updates the order with a new product list.  When an order is received for picking in the picking app, Buzcart computes an optimal, most efficient route to pick all products and returns a sorted list of products. 

Note: BuzCart supports batch-picking, i.e. multiple orders picking in a single journey. In such case, the returned route will refer to a unified list of products, in which each product will appear only once.

input param | meaning
------------ | -------------
products | List<Product> , a list of Product objects
orderid | int, order serial number 
cb | a callback function returning a OrderUpdateResponse object

```java
void orderRefresh(final BuzCartCallback<OrderUpdateResponse> cb)
```
***Description:***  The shopper can always refresh the route. This may be required if for some reason, the shopper didn't follow the suggested route, once refresh button is hit, route is updated based on the current shopper location and the remaining products to be picked.

input param | meaning
------------ | -------------
cb | a callback function returning a OrderUpdateResponse object

```java
void orderClose(final BuzCartCallback<BaseResponse> cb)
```
**Description:** notifies the server that the order is closed

input param | meaning
------------ | -------------
cb | a callback function returning a BaseResponse object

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

**Additional Events**

The SDK supplies an onAzimuthChange event with an direction angle every time a drastic change in direction is made. The event angle is one of the four directions 0, 90 180 or 270. To use this event to rotate the map one has to implement a CompassEventListener in the Activity / Fragment and implement the folowing code:

```java
    @Override
    public void onAzimuthChange(float direction) {
        if (myWebView != null) {
            myWebView.evaluateJavascript("javascript: window.dispatchEvent(new CustomEvent('custom-event',{ 'detail': { 'angle':" +
                    direction + " ,'type': 'rotation' }}))", null);
        }
    }
```  





