# Getting Started

To install: `dotnet install <TBD>` // TODO: Create a nuget package

Add NOData to the queryable (GET) action of your controller
```
[HttpGet]
public string Get([FromQuery] NoDataQuery<MyProductDto> filter)
```
Return the formatted json
```
return new HttpResponseMessage { Content = new StringContent(filter.JsonResult(MyQueryableDataHere.AsQueryable())) };
```

Or return the unformatted response
```
return filter.ApplyQueryable(MyQueryableDataHere.AsQueryable());
```