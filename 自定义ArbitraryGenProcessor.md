【本文中所使用的示例代码均来自demo工程[arbitrarygen-demo-externalengine](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalengine)】

ArbitraryGen总体框架设计是基于Processor（ArbitraryGenProcessor）的，整个代码生成框架是由各个不同功能的Processor组合而成的，包括ArbitraryGen中提供的几个功能引擎（ArbitraryGenEngine）也是都Processor，至于ArbitraryGen的设计我会在《ArbitraryGen设计篇》中详细讲解。


## 添加arbitrarygen-sdk依赖
```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'cc.suitalk.tools:arbitrarygen-sdk:+'
}
```

## 实现ArbitraryGenProcessor接口

```java
package cc.suitalk.tools.arbitrarygen.demo;

import net.sf.json.JSONObject;

import java.util.Map;

import cc.suitalk.arbitrarygen.extension.AGCore;
import cc.suitalk.arbitrarygen.extension.ArbitraryGenProcessor;
import cc.suitalk.arbitrarygen.utils.Log;

/**
 * Created by AlbieLiang on 16/11/28.
 */
public class TestProcessor implements ArbitraryGenProcessor {

    private static final String TAG = "AG.TestProcessor";

    @Override
    public String getName() {
        return "testProcessor";
    }

    @Override
    public String[] getDependencies() {
        return new String[0];
    }

    @Override
    public void onError(int errorCode, String message) {
        Log.e(TAG, "execute processor error, code is '%d', message is '%s'", errorCode, message);
    }

    @Override
    public JSONObject exec(AGCore core, Map<String, ArbitraryGenProcessor> processors, JSONObject args) {
        Log.i(TAG, "execute processor(%s), args(%s)", getName(), args);
        return null;
    }

    @Override
    public void initialize(AGCore core, JSONObject args) {
        Log.i(TAG, "initialize processor(%s), args(%s)", getName(), args);
    }
}
```

`String getName()`方法唯一指定一个Processor，返回的值不能和已有的Processor的重复，否则会出现覆盖；

`String[] getDependencies()`方法这是用于返回指定依赖的Processor的name；

`void initialize(AGCore core, JSONObject args)`为初始化方法，在Processor被初始化的时候initialize方法将被调用，args中就是执行Processor的相应参数的JSON数据；

`JSONObject exec(AGCore core, Map<String, ArbitraryGenProcessor> processors, JSONObject args)`方法是Processor的逻辑代码，在这里实现该Processor提供的功能及能力；

`void onError(int errorCode, String message)`方法是用于处理在执行该Processor时出现的异常的。


## 发布扩展包

只需要将ArbitraryGenProcessor接口实现类TestProcessor打包到jar文件即可，本示例使用的是[arbitrarygen-demo-externalengine](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalengine)工程，编出来的包是ArbitraryGen/arbitrarygen-demo-externalengine.jar。


## 在项目中使用扩展包

### 配置

```gradle
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"
    // external processor argument
    processor {
        // external jar and class of customize processor
        extension {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-engine.jar"
            tClass "cc.suitalk.tools.arbitrarygen.demo.TestProcessor"
        }
        // example processor
        testProcessor {
            message "do smothing"
        }
    }
}
```

在参数配置中，所有的扩展ArbitraryGenProcessor的参数配置都被放在`processor`节点之中，processor中有一个必填字段extension，用于指定动态引入的Processor的jar文件和class。

仔细观察，会发现processor下有一个testProcessor节点，这里是因为我们在实现TestProcessor接口是getName()中返回的就是"testProcessor"，也就是说扩展的ArbitraryGenProcessor可以在processor节点下按照这个规则自定义自己的参数字段和数据。

### 如何使用定制的Processor？

ArbitraryGenProcessor是一个功能的分装，并不会像ArbitraryGenEngine那样会被自动执行，所以这里如果要在使用自定义的ArbitraryGenProcessor的话，需要仔细查阅一下ArbitraryGen中有哪些功能和场景中使用过ArbitraryGenProcessor，下面例举几个场景：

* 本文中介绍的自定义ArbitraryGenProcessor也可以直接在`String[] getDependencies()`指定依赖自定义的Processor，并可以在exec方法中使用
* 《[在Java源文件中生成代码](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E5%9C%A8Java%E6%BA%90%E6%96%87%E4%BB%B6%E4%B8%AD%E7%94%9F%E6%88%90%E4%BB%A3%E7%A0%81)》中通过Annotation的方式使用Processor
* 《[在Java源文件中生成代码](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E5%9C%A8Java%E6%BA%90%E6%96%87%E4%BB%B6%E4%B8%AD%E7%94%9F%E6%88%90%E4%BB%A3%E7%A0%81)》中通过Psychic XML配置的方式使用Processor


开发者可以参考上面流程自行实现定制Processor。更多扩展能力请移步[wiki首页](https://github.com/AlbieLiang/ArbitraryGen/wiki#%E6%89%A9%E5%B1%95)