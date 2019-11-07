## Lambda - Java 8

```
compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}
```

## Dependências

```
/*########################### ReactiveX ######################################*/
implementation "io.reactivex.rxjava2:rxjava:2.1.9"
implementation "io.reactivex.rxjava2:rxandroid:2.0.2"

/*########################### Android Room ######################################*/
implementation "android.arch.persistence.room:runtime:1.1.1"
annotationProcessor "android.arch.persistence.room:compiler:1.1.1"
implementation "android.arch.persistence.room:rxjava2:1.1.1"

/*########################### Retrofit ######################################*/
implementation "com.squareup.retrofit2:adapter-rxjava2:2.3.0"
implementation "com.squareup.retrofit2:retrofit:2.4.0"
implementation "com.squareup.okhttp3:logging-interceptor:3.4.1"

/*########################### ViewModel e LiveData ######################################*/
implementation "androidx.lifecycle:lifecycle-extensions:2.0.0"
implementation "androidx.lifecycle:lifecycle-common-java8:2.0.0"
implementation "androidx.lifecycle:lifecycle-reactivestreams:2.0.0"

/*########################### GSON ######################################*/
implementation "com.google.code.gson:gson:2.8.5"
implementation "com.squareup.retrofit2:converter-gson:2.4.0"

/*########################### Facebook Stetho ######################################*/
implementation "com.facebook.stetho:stetho:1.5.0"
implementation "com.facebook.stetho:stetho-okhttp3:1.5.0"

/*########################### Picasso ######################################*/
implementation 'com.squareup.picasso:picasso:2.71828'
```

**Android Retrofit**

Caso use o Android Retrofit, precisa permitir que o app acesse a internet, adicionando o código abaixo dentro de `<manifest>` no AndroidManifest.xml.

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```