# Initializing an instance of RecyclerView
First step, instantiate the RecyclerView in your Activty's OnCreate method:

```java
public class MainActivity extends AppCompatActivity implements View.OnClickListener {
    private final String TAG = this.getClass().getSimpleName();
    private Retrofit retrofit;
    // notice that we are using ButterKnife to bind the RecyclerView to our priceList variable
    @BindView(R.id.quoteList)
    RecyclerView priceList;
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
```

Here a breakdown on what's going on:
1. `@BindView(R.id.quoteList)` finds the recycler view by its' resource id and assigns it to the `priceList` variable.
2. `priceList.setHasFixedSize(true)` allows the RecyclerView to optimize its' layout.
3. `priceList.setLayoutManager(new LinearLayoutManager(this))` assigns a simple vertical, linear layout format to the RecyclerView. This is the normal vertical list that we are all familiar with.
4. `adapter = new PriceAdapter(this)` instantiates our custom RecyclerView.Adapter<MyCustomeViewHolder>. The adapter is were all the magic happens.
5. `priceList.setAdapter(adapter)` assigns our custom adapter to the RecyclerView.

## RecyclerView.Adapter\<MyCustomViewHolder\>
What a pain in the butt. Nothing should be this hard to figure out. Went through half a dozen examples before piecing this together.

```java
public class PriceAdapter extends RecyclerView.Adapter<PriceAdapter.PriceViewHolder> {
    private Context context;
    private DateFormat localDateTimeFormat;

    PriceAdapter(Context context) {
        this.context = context;
        localDateTimeFormat = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss.SSS aa Z", Locale.getDefault());
    }

    @NonNull
    @Override
    public PriceAdapter.PriceViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(context).inflate(R.layout.recycler_view_item, parent, false);
        return new PriceViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull PriceViewHolder holder, int position) {
        if (position >= 0 && position < PriceModel.Instance.size()) {
            PriceDataPoint dp = PriceModel.Instance.get(position);
            int id = dp.Date.getTime() % 2 == 0 ? R.drawable.ic_green_up_arrow : R.drawable.ic_red_down_array;
            holder.indicator.setImageDrawable(context.getDrawable(id));
            holder.content1.setText(String.format(Locale.getDefault(), "Price: $%.2f", dp.Price));
            holder.content2.setText(String.format(Locale.getDefault(), "Date: %s", localDateTimeFormat.format(dp.Date)));
            holder.content3.setText("Super");
        }
    }

    @Override
    public int getItemCount() {
        return PriceModel.Instance.size();
    }

    static class PriceViewHolder extends RecyclerView.ViewHolder{
        @BindView(R.id.UpDownIndicator)
        ImageView indicator;
        @BindView(R.id.content1)
        TextView content1;
        @BindView(R.id.content2)
        TextView content2;
        @BindView(R.id.content3)
        TextView content3;

        PriceViewHolder(@NonNull View itemView) {
            super(itemView);

            ButterKnife.bind(this, itemView);
        }
    }
}
```