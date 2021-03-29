# MongoDB Schema
______________________________________________________________________

## UserSchema
|Collection Name|Data Type|Details|
|---|---|---|
|handle|String|required|
|email|String|required|
|password|String|required|
|portfolioImage|Buffer|required ** bonus feature|
|date|Date|default:Date.now|

## UserOrdersSchema
|Collection Name|Data Type|Details|
|---|---|---|
|user|Schema.Types.ObjectId|ref: 'users'|
|item|Schema.Types.ObjectId|ref: 'items'|
|quantity|Number|required|
|totalCost|Decimal128|required|
|date|Date|default:Date.now|

## Item
|Collection Name|Data Type|Details|
|---|---|---|
|itemName|String|required|
|price|Number|required|
|description|String|required|
|date|Date|default:Date.now|

## Review
|Collection Name|Data Type|Details|
|---|---|---|
|user|Schema.Types.ObjectId|ref: 'users'|
|item|Schema.Types.ObjectId|ref: 'items'|
|rating|Number|required|
|review|String|required|
|date|Date|default:Date.now|

## Store
|Collection Name|Data Type|Details|
|---|---|---|
|user|Schema.Types.ObjectId|ref: 'users'|
|storeName|String|required|
|address|String|required|
|description|String|required|

