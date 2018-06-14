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

Copy your lua source code to android assets/lua folder
-----------------------------
Our demo lua source code is in the [luaSrc folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/src/Projects/LuaSrc), you need to copy the source code your need to assets/lua folder, you can also add your own lua file to assets/lua folder.

Initialization Luakit
-----------------------------
Add below code to your entrance of your app

```java
LuaHelper.startLuaKit(this);
```
Create your own business model
-----------------------------

Refer to [Demo.java](https://github.com/williamwen1986/Luakit/blob/master/LuaKitProject/AndroidFrameWork/luakit/src/main/java/com/common/luakit/Demo.java) and [Demo jni](https://github.com/williamwen1986/Luakit/blob/master/LuaKitProject/src/Projects/jni/com_common_luakit_Demo.cpp). com_common_luakit_Demo.cpp file demonstrate how to connect android and lua, the below code is very similar between every bridging function, you can write a script to auto generate the bridging code

```c++
static void pushLuaObject()
{
    lua_State * L = BusinessThread::GetCurrentThreadLuaState();
    BEGIN_STACK_MODIFY(L)
    std::string lua = "TEM_OC_OBJECT = require('WeatherManager')"; 
    doString(L, lua.c_str());
    lua_getglobal(L, "TEM_OC_OBJECT");
    lua_pushnil(L);
    lua_setglobal(L, "TEM_OC_OBJECT");
    END_STACK_MODIFY(L, 1)
}

JNIEXPORT jobjectArray JNICALL Java_com_common_luakit_Demo_getWeatherNative
  (JNIEnv *env, jclass c)
{
	lua_State * L = BusinessThread::GetCurrentThreadLuaState();
    BEGIN_STACK_MODIFY(L)
    pushLuaObject();
    lua_pushstring(L, "getWeather");
    lua_rawget(L, -2);
    jobjectArray ret = NULL;
    if (lua_isfunction(L, -1)) {
        int err = lua_pcall(L, 0, 1, 0);
        if (err != 0) {
            luaError(L,"getWeather call error");
        } else {
            ret = (jobjectArray)object_copyToJava(L, env,-1);
        }
    } else {
         luaError(L,"getWeather call error no such function");
    }
    END_STACK_MODIFY(L, 0)
    return ret;
}

JNIEXPORT void JNICALL Java_com_common_luakit_Demo_loadWeatherNative
  (JNIEnv *env, jclass c, jobject callback)
 {
 	lua_State * L = BusinessThread::GetCurrentThreadLuaState();
    BEGIN_STACK_MODIFY(L)
    pushLuaObject();
    lua_pushstring(L, "loadWeather");
    lua_rawget(L, -2);
    if (lua_isfunction(L, -1)) {
        object_fromjava(L, env ,callback);
        int err = lua_pcall(L, 1, 0, 0);
        if (err != 0) {
            luaError(L,"loadWeather call error");
        }
    } else {
        luaError(L,"loadWeather call error no such function");
    }
    END_STACK_MODIFY(L, 0)
 }
```
The goal of the above jni code is to connect the [lua file](https://github.com/williamwen1986/Luakit/blob/master/LuaKitProject/src/Projects/LuaSrc/WeatherManager.lua) , the lua code is the finally working code

```lua
local _weatherManager = {}

local Table = require('orm.class.table')
local _weatherTable = Table("weather")

_weatherManager.getWeather = function ()
	return _weatherTable.get:all():getPureData()
end

_weatherManager.parseWeathers = function (responseStr,callback)
	local t = cjson.decode(responseStr)
	local weatherTable = _weatherTable
	local ret = {}
	if t and t.weather and t.weather[1] and t.weather[1].future then
		weatherTable.get:delete()
		local city = t.weather[1].city_name
		for i,v in ipairs(t.weather[1].future) do
			local t = {}
			t.wind = v.wind
			t.date = v.date
			t.low = tonumber(v.low)
			t.high = tonumber(v.high)
			t.id = i
			t.city = city
			local weather = weatherTable(t)
			weather:save()
			table.insert(ret,weather:getPureData())
		end
	end
	if callback then
		callback(ret)
	end
end

_weatherManager.loadWeather = function (callback)
	lua.http.request({ url  = "http://tj.nineton.cn/Heart/index/all?city=CHSH000000",
		onResponse = function (response)
			if response.http_code ~= 200 then
				if callback then
					callback(nil)
				end
			else
				lua.thread.postToThread(BusinessThreadLOGIC,"WeatherManager","parseWeathers",response.response,function(data)
					if callback then
						callback(data)
					end
				end)
			end
		end})
end

return _weatherManager
```
Maintain your own jni project
-----------------------------

Luakit is provide a integrated jni project in [the folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/src/Projects/jni), you can go to this path in the console, and type the below command. Luakit is compile with [android-ndk-r10e](https://developer.android.com/ndk/downloads/older_releases#ndk-10c-downloads)

```
ndk-build clean  NDK_PROJECT_PATH=. NDK_APPLICATION_MK=Application.mk NDK_MODULE_PATH=../../Projects

ndk-build  NDK_PROJECT_PATH=. NDK_APPLICATION_MK=Application.mk NDK_MODULE_PATH=../../Projects 

```