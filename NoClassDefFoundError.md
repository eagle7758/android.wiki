# ##  //以下  兼容Android 5.0以下机型的方法
    //1.defaultConfig -->  multiDexEnabledtrue 设为true
    //2.dependencies --> 导入第三方依赖库 compile 'com.android.support:multidex:1.0.0'
    //3.使用自定义的Application继承MultiDexApplication这个类
    //  或者  重写Application的方法attachBaseContext()，并调用MultiDex.install()；
