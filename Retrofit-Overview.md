# Using Retrofit Annotations
Figuring this out took way too much time. Here're some pointers:
1. Read the online [documentation](https://square.github.io/retrofit/2.x/retrofit/)
2. Read Retrofit's [home page](https://square.github.io/retrofit)

## Annotation Cheat Sheet
```java
public interface IntrinioApi {
    @GET("indices/stock_market/{index}/data_point/level/number")
    Call<String> getPrice(@HeaderMap Map<String,String> headers, @Path("index") String index, @Query("api_key") String key);
}
```

### Call\<String\>
Since we've added the Retrofit ScalarsConverter factory first, we can retrieve the entire HTTP response body as a string. This is very convenient, since Intrinio's API returns market indices as a non-JSON string.

### @HeaderMap or @Header?
Either will do. Use @HeaderMap if you need to include more than one header, otherwise just use @Header and add the header as a parameter `String`.

### @Path("index")
This couldn't be simpler. Whatever substitution value, i.e. {token}, you specify in the HTTP path gets replaced by the String parameter that you pass in. The HTTP path specified in the GET-verb annotation
```java
@GET("indices/stock_market/{index}/data_point/level/number")
```
is transformed by `getPrice(..., "SPC", ...)` to
```
https://my.base.url/indices/stock_market/SPC/data_point/level/number
```

### @Query("api_key")
Add query key-value pairs to the HTTP request.
```java
getPrice(..., "SPC", "abc123xyz456")
```
is transformed to
```
https://my.base.url/indices/stock_market/SPC/data_point/level/number?api_key=abc123xyz456
```
