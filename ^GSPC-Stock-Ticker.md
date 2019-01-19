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
```gradle
dependencies {
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation 'androidx.appcompat:appcompat:1.1.0-alpha01'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'

    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'androidx.test:runner:1.1.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.1.1'
}
```
## Including ButterKnife
As of Jan 15, 2019, ButterKnife is not compatible with `'com.android.tools.build:gradle:3.3.0'` build tools and the AndroidX 'Jetifier' process. In order to get the ButterKnife library and annotation processor to work, the general consensus is to 
* Black-list ButterKnife from being jetified
* Use the latest build of ButterKnife

Black-list ButterKnife by adding the following line to the `gradle.properties` file:
```
android.jetifier.blacklist = butterknife-compiler
```

Add `Sonatype SNAPSHOTs` to the **project's** `build.gradle` dependencies:
```gradle
allprojects {
    repositories {
        ⋮
        maven {
            name 'Sonatype SNAPSHOTs'
            url 'https://oss.sonatype.org/content/repositories/snapshots/'
        }
    }
}
```

Add the ButterKnife dependencies:

```gradle
dependencies {
    ⋮
    implementation 'com.jakewharton:butterknife:9.0.0-SNAPSHOT'
    annotationProcessor 'com.jakewharton:butterknife-compiler:9.0.0-SNAPSHOT'
    ⋮
}
```
## Set-up Retrofit
There was nothing simple about figuring out how to set up Retrofit to accept `String` data as well as JSON data in the body of the HTTP response. After a couple of hours of Googling I concluded this is one way to set up Retrofit:
1. Add the following to the app `build.gradle` dependencies
    1. Retrofit
    2. Google GSON
    3. Retrofit's GSON converter
    4. Include Retrofit Scalars converter
2. In code, make sure to add the Scalar converter factory before the GSON converter factory

```groovy
    implementation 'com.squareup.retrofit2:retrofit:2.5.0'
    implementation 'com.google.code.gson:gson:2.8.5'
    implementation 'com.squareup.retrofit2:converter-gson:2.4.0'
    implementation 'com.squareup.retrofit2:converter-scalars:2.1.0'
```
Add the convert factories in the right order: Scalars first, then GSON. 
```java
    public static Retrofit getRetrofit(){
        Gson gson = new GsonBuilder().setLenient().create();

        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(baseUrl)
                .addConverterFactory(ScalarsConverterFactory.create())
                .addConverterFactory(GsonConverterFactory.create(gson))
                .build();

        return retrofit;
    }
```