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
* black-list ButterKnife from being jetified
* Use the latest build of ButterKnife

Add the following to your `gradle.properties` file:
```
android.jetifier.blacklist = butterknife-compiler
```

Add `Sonatype SNAPSHOTs` to the project dependencies:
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

Add your ButterKnife dependencies:

```gradle
dependencies {
    ⋮
    implementation 'com.jakewharton:butterknife:9.0.0-SNAPSHOT'
    annotationProcessor 'com.jakewharton:butterknife-compiler:9.0.0-SNAPSHOT'
    ⋮
}
```

