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

***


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

***

## Picking API functions
_**1. register**_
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

***

_**2. Order Update**_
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

***

_**3. Product Update**_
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

***

_**4. Route Refresh**_
```java
void orderRefresh(final BuzCartCallback<OrderUpdateResponse> cb)
```
***Description:***  The shopper can always refresh the route. This may be required if for some reason, the shopper didn't follow the suggested route, once refresh button is hit, route is updated based on the current shopper location and the remaining products to be picked.

input param | meaning
------------ | -------------
cb | a callback function returning a OrderUpdateResponse object

***

_**5. Close Order**_
```java
void orderClose(final BuzCartCallback<BaseResponse> cb)
```
**Description:** notifies the server that the order is closed

input param | meaning
------------ | -------------
cb | a callback function returning a BaseResponse object

***

**_6. Update Triggers_**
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

***

_**7. Trigger Ack**_
```java
void triggerAck(String triggerId, final BuzCartCallback<BaseResponse> cb)
```
**Description:** Acknowledging trigger activation in order to update the time and number of activations as defined in triggers metadata.

input param | meaning
------------ | -------------
triggerId | String (e.g. "124")
cb | a callback function returning a BaseResponse object

***

_**8. Unregister**_
```java
void unregister(final BuzCartCallback<BaseResponse> cb)
```
**Description:** unregisters a user with IntraPosition
 
input param | meaning
------------ | -------------
cb | a callback function returning a BaseResponse object








