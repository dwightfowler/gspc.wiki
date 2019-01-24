# Overview
I want to develop a set of simple templates that show how to use all the major components of Android. This example uses Retrofit to call the `https://api-v2.intrinio.com/` RESTful API. It retrieves the latest value of the S&P 500 index, and displays the result in a RecyclerView list.

# The RecyclerView Example
This is an Android app that demonstrates the key components you need to implement to use a [RecyclerView](https://developer.android.com/guide/topics/ui/layout/recyclerview). This app includes several other 3rd party libraries:
* [AndroidX](https://developer.android.com/jetpack/androidx/)
* [ButterKnife](http://jakewharton.github.io/butterknife/)
* [Retrofit](https://square.github.io/retrofit/)
* [GSON](https://github.com/google/gson)

## Setting up AndroidX
I chose to include AndroidX from the initial project creation dialog.
![AndroidX check-box](https://github.com/dwightfowler/gspc/blob/master/wiki/images/AndroidX.png)

It automatically adds the following items to the app module's `build.gradle` dependencies:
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
As of Jan 15, 2019, ButterKnife is not compatible with `'com.android.tools.build:gradle:3.3.0'` build tools and the AndroidX 'Jetifier' process. In order to get the ButterKnife library and annotation processor to work:
* Black-list ButterKnife from being jetified
* Use the latest SNAPSHOT build of ButterKnife
* Also, we need to set Java version compatibility to 1.8

For AndroidX, Black-list ButterKnife by adding the following line to the `gradle.properties` file:
```properties
# Prevent ButterKnife from getting caught up in the Android-X jetifier
android.jetifier.blacklist = butterknife-compiler

# Run annotation processing in a separate task and make compilation incremental
# This eliminates a gradle compile warning
android.enableSeparateAnnotationProcessing=true
```

If using the older support libraries, turn off desugaring to eliminate compile-time warnings:

```properties
android.enableSeparateAnnotationProcessing=true

android.enableD8=true
android.enableD8.desugaring=false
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

Include ButterKnife's SNAPSHOT builds in the **app**'s dependencies:

```gradle
dependencies {
    ⋮
    implementation 'com.jakewharton:butterknife:9.0.0-SNAPSHOT'
    annotationProcessor 'com.jakewharton:butterknife-compiler:9.0.0-SNAPSHOT'
    ⋮
}
```

Set Java version compatibility to 1.8

```gradle
android {
    ⋮
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    ⋮
}
```

## Set-up Retrofit
There was nothing simple about figuring out how to set up Retrofit to accept `String` data as well as JSON data in the body of the HTTP response. After a couple of hours of Googling I concluded this is one way to set up Retrofit:
1. Add the following to the app module's `build.gradle` dependencies
    1. Retrofit
    2. Google GSON
    3. Retrofit's GSON converter
    4. Retrofit's Scalars converter
2. In code, make sure to add the Scalar converter factory before the GSON converter factory

```gradle
dependencies {
    ⋮
    implementation 'com.squareup.retrofit2:retrofit:2.5.0'
    implementation 'com.google.code.gson:gson:2.8.5'
    implementation 'com.squareup.retrofit2:converter-gson:2.4.0'
    implementation 'com.squareup.retrofit2:converter-scalars:2.1.0'
    ⋮
}
```
Add the convert factories in the right order: Scalars first, then GSON. 
```java
public class WebServices {

    public static Retrofit getRetrofit(){
        Gson gson = new GsonBuilder().setLenient().create();

        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(baseUrl)
                .addConverterFactory(ScalarsConverterFactory.create())
                .addConverterFactory(GsonConverterFactory.create(gson))
                .build();

        return retrofit;
    }
}
```