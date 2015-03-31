# baasicKeyValueRouteService

Baasic Key-Value Route Service provides Baasic route templates which can be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. `baasicKeyValueService` uses `baasicKeyValueRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicKeyValueRouteService.find() 

Parses find key value route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicKeyValueRouteService.find.expand({searchQuery: "<search-phrase>"});               
```


### baasicKeyValueRouteService.get() 

Parses get key value route which must be expanded with the Id of the previously created key value resource in the system.


**Example**:
```js
baasicKeyValueRouteService.get.expand({id: "<key-value-id>"});               
```


### baasicKeyValueRouteService.create() 

Parses create key value route; this URI template does not expose any additional options.


**Example**:
```js
baasicKeyValueRouteService.create.expand({});              
```


### baasicKeyValueRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicKeyValueRouteService.parse("route/{?embed,fields,options}").expand({embed: "<embedded-resource>"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

