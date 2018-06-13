Create a new project with Android Studio
-----------------------------
If you have your own project , skip this step

Copy the src code and framework
-----------------------------
Copy [source code folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/src) and [android framework folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/AndroidFrameWork) to the rootPath of your project

Add dependence
-----------------------------
Open your project, add jniLibs.srcDir to your app build.gradle, such as below

```	
apply plugin: 'com.android.application'

android {
    compileSdkVersion 26
    defaultConfig {
		...
    }
    buildTypes {
       ...
    }
    //add jniLibs.srcDir
    sourceSets{
        main{
            jniLibs.srcDir '../src/Projects/jni/libs'
        }
    }
}
```

Comming soon ......
-----------------------------