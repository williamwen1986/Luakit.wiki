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

Add two modules in [AndroidFrameWork folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/AndroidFrameWork) [lib_chromium](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/AndroidFrameWork/lib_chromium) and [luakit](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/AndroidFrameWork/luakit) to your project. 

File->New->Import Module

Modify Project stucture to add dependence

File->Project Stucture->select your app->Dependencies-> + -> Module Dependency ->  select lib_chromium and luakit

Initialization Luakit
-----------------------------
Add below code to your entrance of your app

```java
LuaHelper.startLuaKit(this);
```

Comming soon ......
-----------------------------