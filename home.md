## Key-Value Module

Baasic AngularJS Key-Value services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

#### baasicKeyValueService

Baasic Key-Value Service provides an easy way to consume Baasic Key-Value REST API.

Here are a few examples on how to use the `baasicKeyValueService`:

```javascript
var id = "<key>";
baasicKeyValueService.get(id)
    .success(function(data) {
        // data variable contains a single key-value object that match the key/id
    });
```

```javascript
var options = { searchQuery: "<search-phrase>", page: 1, rpp: 10 };
baasicKeyValueService.find(options)
    .success(function(data) {
        // data variable contains a collection of key-value objects that match the filtering parameters
    });
```
__Note__
For functions such as `update` and `remove` that don't use `baasicKeyValueRouteService` for obtaining route templates, routes can be obtained from key-value (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(keyValueObject);
var uri = params["model"].links('delete').href;
// i.e. if the keyValueObject had the following id: "myKey"
// the uri would yield "/key-values/myKey"
```

For more information please visit the [keyValueService](services-keyValueService) documentation.

#### baasicKeyValueRouteService

Baasic Key-Value Route Service provides Baasic route templates which can be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. `baasicKeyValueService` uses `baasicKeyValueRouteService` to obtain a part of needed routes while the other part is obtained through HAL. `baasicKeyValueRouteService` by convention uses the same function names as `baasicKeyValueService`.

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "<search-phrase>", page: 1, rpp: 10 };
var uri = baasicKeyValueRouteService.find.expand(params);
// uri will yield "/key-values/?searchQuery=<search-phrase>&page=1&rpp=10"
```

For more information please visit the [keyValueRouteService](services-keyValueRouteService) documentation.