# baasicKeyValueService

Baasic Key-Value Service provides an easy way to consume Baasic Key-Value REST API.



* * *

### baasicKeyValueService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of key value resources.


**Example**:
```js
baasicKeyValueService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "key",
  orderDirection : "desc",
  search : "<search-phrase>"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicKeyValueService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the key value resource.


**Example**:
```js
baasicKeyValueService.get("<key-value-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicKeyValueService.create() 

Returns a promise that is resolved once the create key value action has been performed.


**Example**:
```js
baasicKeyValueService.create({
  key : "<key>",
  value : "<value>", 
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicKeyValueService.update() 

Returns a promise that is resolved once the update key value action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.value = "<new-value>";
baasicKeyValueService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicKeyValueService.remove() 

Returns a promise that is resolved once the remove action has been performed. If the action is successfully completed the key value resource is permanently removed from the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicKeyValueService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

