Create a new project with xcode
-----------------------------
If you have your own project , skip this step

Copy the src code and framework
-----------------------------
Copy [source code folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/src) and [IOS framework folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/IOSFrameWork) to the rootPath of your project

Add dependence
-----------------------------
Open your app project, open Luakit/LuaKitProject/IOSFrameWork folder, drag the Luakit.xcodeproj to your project.

Go to Build Settings and Add Header Search Paths as below

```	
$(SRCROOT)/src/Projects
$(SRCROOT)/src/Projects/curl-7.43.0/include
$(SRCROOT)/src/Projects/lua-5.1.5/lua
$(SRCROOT)/src/Projects/common
$(SRCROOT)/IOSFrameWork/Luakit/OCHelper
```

Add Library Search Paths as below

```	
$(SRCROOT)/src/Projects/openssl/lib
```

Go Build Phases -> Target Dependencies -> add Luakit

Go Build Phases -> Link Binary With Libraries -> add libLuakit.a , libz.tbd , libssl.a and libcrypto.a

libssl.a and libcrypto.a locate in [the folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/src/Projects/openssl/lib) src/Projects/openssl/lib/ 

Add the lua source to your project
-----------------------------
Our demo lua source code is in the [luaSrc folder](https://github.com/williamwen1986/Luakit/tree/master/LuaKitProject/src/Projects/LuaSrc), src/Projects/LuaSrc

Initialization Luakit
-----------------------------
Add below code to your entrance of your app. In most cases , you can do this in main function, modify your main file name from main.m to main.mm and add below code

```object-c
#import <UIKit/UIKit.h>
#import "AppDelegate.h"
#include "base/command_line.h"
#include "base/memory/scoped_ptr.h"
#include "common/business_main_delegate.h"
#include "common/business_runtime.h"
#include "tools/lua_helpers.h"
#include "base/thread_task_runner_handle.h"
#include "common/base_lambda_support.h"
extern "C" {
#include "lua.h"
#include "lualib.h"
#include "lauxlib.h"
}

int main(int argc, char * argv[]) {
	CommandLine::Init(argc, argv);
	NSString *bundlePath = [[NSBundle mainBundle] bundlePath];
	luaSetPackagePath([bundlePath cStringUsingEncoding:NSUTF8StringEncoding]);
	setXXTEAKeyAndSign("2dxLua", strlen("2dxLua"), "XXTEA", strlen("XXTEA"));
	scoped_ptr<BusinessMainDelegate> delegate(new BusinessMainDelegate());
	scoped_ptr<BusinessRuntime> business_runtime(BusinessRuntime::Create());
	business_runtime->Initialize(delegate.get());
	business_runtime->Run();
	@autoreleasepool {
	    return UIApplicationMain(argc, argv, nil, NSStringFromClass([AppDelegate class]));
	}
}
```

Create your own business model
-----------------------------
