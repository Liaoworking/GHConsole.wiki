

# 场景及问题描述：

常规的开发过程中，只有在手机连接电脑调试时才能够看到打印日志。一旦手机与电脑失去连接便不知道app控制台NSLog 输出了什么。

在开发和提交测试的过程中，看不到控制台打印出的日志很难去对部分bug进行定位和**把锅甩后台**。

为解决这种开发和测试人员测试过程中的不便，可使用**GHConsole** 框架解决这种问题。



# GHConsole
     简单、便捷的将控制台打印的内容显示到你的app上不起眼的地方，可通过双击全屏显示log日志。
     对于开发过程测试过程中的小伙伴查看log日志，检查后台接口提供了一种更方便、无线的方式。
     # 项目上线注释掉GHConsole启动代码即可

[![Pod Version](https://img.shields.io/badge/Pod-1.4.0-6193DF.svg)](https://cocoapods.org/)
![Swift Version](https://img.shields.io/badge/xCode-9.1+-blue.svg)
![Swift Version](https://img.shields.io/badge/iOS-7.0+-blue.svg) 
![Plaform](https://img.shields.io/badge/Platform-iOS-lightgrey.svg)
![License MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg) 

![Alt text](http://oyrr7ye20.bkt.clouddn.com/GHOwn/Untitled.gif)


## 安装
只需将GHConsole文件夹拖入你的项目中，或者使用CocoaPods集成即可。


#### CocoaPods
你可以在你的 `Podfile`文件中添加下面的代码，安装pod文件即可:

```ruby
platform :ios, '7.0'
use_frameworks!

target 'your_project_name' do
	pod 'GHConsole'
end
```

## 举个栗子

执行GHConsole打印方法并添加GGLog ( )后，便会在你项目不起眼的地方显示控制台打印信息。 GHConsole将会作为一个view添加到你的window上。
项目上线注释掉GHConsole启动代码即可

 [你可以点击这里找到对应demo](https://github.com/liaoworking/GHConsole)

#### 使用GHConsole

你只需要在项目启动的时候 运行GHConsole的初始化方法即可。


```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
   [[GHConsole sharedConsole]startPrintLog];
    return YES;
}
```

然后在你需要打印的地方像NSLog( )使用方法一样通过GGLog( )来打印你想要显示的内容。

```Objective-C
GGLog(@"This is some log I just want to show in GHConsole")；




  NSDictionary *parameterDict = @{@"paraKey1":@"paraValue1",
                                    @"paraKey2":@"paraValue2",
                                    @"paraKey3":@"paraValue2"
                                    }
GGLog(@"%@",parametersDict);

//if you  want to see the responsJSon from the API, you can just use GGLog( ) like NSLog( ) here.
GGLog(@"%@",responsJSON);
```
当你双击屏幕右边的GHConsole GHConsole便会全屏显示。同理双击退出全屏显示.

![Alt text](http://img.njbanban.com/GHOwn/67732829-C757-49AB-B7A4-2089124C580E.png)

#### 停止使用GHConsole

当你不需要使用GHConsole时 你只需调用下面的方法

```Objective-C
[GHConsole shareConsole]stop];
```

或者直接在appDelegate中注释掉GHConsole的初始化方法。

```Objective-C
//[[GHConsole sharedConsole]startPrintLog];
```

#### 优点
GHConsole显示在你app中不起眼的位置，完全不会影响日常开发，多种动画手势，双击全屏方便查看控制台打印内容。

整个框架仅仅包括

**GHConsole.h**

**GHConsole.m**     
两个文件 方便添加及移除。

GGLog( )与传统的NSLog( )相比会把打印的方法名和行数显示出来，更容易定位打印位置。


添加了一键清除log日志的按钮，更加贴近原生XCode控制台的体验。
添加了保存日志和读取已保存日志的按钮，方便突发性错误的记录日志存储和读取，为你的开发添砖加瓦！
#### 配置

因为GHConsole的使用目的以及集成方法太简单，就没有任何的相关配置。如有你有任何的开发上的需求 可以通过git或者直接给我发邮件联系我。


## 需要环境
- iOS 7.0+


## 元数据

LiaoWorking - [Blog](https://liaoworking.com) - [FB](https://www.facebook.com/guanghui.liao.3)







