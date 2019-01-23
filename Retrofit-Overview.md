# Using Retrofit Annotations
Figuring this out took way too much time. Here're some pointers:
1. Read the online [documentation](https://square.github.io/retrofit/2.x/retrofit/)
2. Read Retrofit's [home page](https://square.github.io/retrofit)

## Simple Code Example
Set up the MainActivity

```java
public class MainActivity extends AppCompatActivity {
    private final String TAG = this.getClass().getSimpleName();
    @BindView(R.id.quoteList)
    RecyclerView priceList;
    private Retrofit retrofit;
    private PriceAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        ButterKnife.bind(this);

        retrofit = IntrinioController.getRetrofit();

        priceList.setHasFixedSize(true);
        priceList.setLayoutManager(new LinearLayoutManager(this));
        adapter = new PriceAdapter(this);
        priceList.setAdapter(adapter);
    }

    @OnClick(R.id.refreshMarketIndex)
    public void onClick(View item) {
        IntrinioApi api = retrofit.create(IntrinioApi.class);
        Map<String, String> headers = new HashMap<>();
        headers.put("Authorization", IntrinioController.key);
        Call<String> call = api.getPrice(headers, "ind_NX6GzO", IntrinioController.key);
        call.enqueue(new Callback<String>() {
            @Override
            public void onResponse(Call<String> call, Response<String> response) {
                for (Map.Entry<String, List<String>> header : call.request().headers().toMultimap().entrySet()) {
                    Log.i(TAG, "Header: " + header.getKey() + " = " + header.getValue().get(0));
                }
                if (response.isSuccessful()) {
                    String sPrice = response.body();
                    Log.i(TAG, "Message: " + sPrice);
                    float price = sPrice == null || sPrice.isEmpty() ? 0.0f : Float.parseFloat(sPrice);
                    PriceModel.Instance.add(new PriceDataPoint(price, new Date()));
                    adapter.notifyDataSetChanged();
                } else {
                    Log.e(TAG, "HTTP Result Code: " + response.code());
                    try {
                        Log.e(TAG, "Error Response: " + response.errorBody().string());
                    } catch (IOException ignore) {
                    }
                }
            }

            @Override
            public void onFailure(Call<String> call, Throwable t) {
                Log.e(TAG, t.getMessage());
                for (Map.Entry<String, List<String>> header : call.request().headers().toMultimap().entrySet()) {
                    Log.i(TAG, "Header: " + header.getKey() + " " + header.getValue().get(0));
                }
            }
        });
    }
}
```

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
