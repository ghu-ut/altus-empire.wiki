# MongoDB Schema
______________________________________________________________________

## UserSchema
|Collection Name|Data Type|Details|
|---|---|---|
|handle|String|required|
|email|String|required|
|password|String|required|
|date|Date|default:Date.now|

## UserOrdersSchema
|Collection Name|Data Type|Details|
|---|---|---|
|user|Schema.Types.ObjectId|ref: 'users'|
|quantity|Number|required|
|totalCost|Decimal128|required|
|date|Date|default:Date.now|

## Item
