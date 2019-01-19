# Simple RecyclerView Template
This is an Android app that demonstrates the key components you need to implement to use a [RecyclerView](https://developer.android.com/guide/topics/ui/layout/recyclerview). This app includes several other 3rd party libraries:
* [AndroidX](https://developer.android.com/jetpack/androidx/)
* [ButterKnife](http://jakewharton.github.io/butterknife/)
* [Retrofit](https://square.github.io/retrofit/)
* [GSON](https://github.com/google/gson)

## Setting up AndroidX
I chose to include AndroidX from the initial project creation dialog.
![AndroidX check-box](https://github.com/dwightfowler/gspc/blob/master/wiki/images/AndroidX.png)

It adds the following to the app module dependencies:
```groovy
dependencies {
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation 'androidx.appcompat:appcompat:1.1.0-alpha01'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
    implementation 'androidx.recyclerview:recyclerview:1.0.0'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'androidx.test:runner:1.1.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.1.1'
}
```

