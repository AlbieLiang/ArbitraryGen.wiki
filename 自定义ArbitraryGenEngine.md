【本文中所使用的示例代码均来自demo工程[arbitrarygen-demo-externalengine](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalengine)】

ArbitraryGenEngine继承自ArbitraryGenProcessor接口，其区别在于可以在ArbitraryGen启动时，自动被执行。

## 添加arbitrarygen-sdk依赖
```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'cc.suitalk.tools:arbitrarygen-sdk:+'
}
```

## 实现ArbitraryGenEngine接口

```java
package cc.suitalk.tools.arbitrarygen.demo;

import net.sf.json.JSONObject;

import java.util.Map;

import cc.suitalk.arbitrarygen.extension.AGCore;
import cc.suitalk.arbitrarygen.extension.ArbitraryGenEngine;
import cc.suitalk.arbitrarygen.extension.ArbitraryGenProcessor;
import cc.suitalk.arbitrarygen.utils.Log;

/**
 * Created by AlbieLiang on 16/11/6.
 */
public class TestEngine implements ArbitraryGenEngine {

    private static final String TAG = "AG.TestEngine";

    @Override
    public String getName() {
        return "testEngine";
    }

    @Override
    public String[] getDependencies() {
        return new String[0];
    }

    @Override
    public void onError(int errorCode, String message) {
        Log.e(TAG, "execute engine error, code is '%d', message is '%s'", errorCode, message);
    }

    @Override
    public JSONObject exec(AGCore core, Map<String, ArbitraryGenProcessor> processors, JSONObject args) {
        Log.i(TAG, "execute engine(%s), args(%s)", getName(), args);
        return null;
    }

    @Override
    public void initialize(AGCore core, JSONObject args) {
        Log.i(TAG, "initialize engine(%s), args(%s)", getName(), args);
    }
}
```

`String getName()`方法唯一指定一个Engine，返回的值不能和已有的Engine的重复，否则会出现覆盖；(同时也不能和Processor的name重复)

`String[] getDependencies()`方法这是用于返回指定依赖的Processor的name；

`void initialize(AGCore core, JSONObject args)`为初始化方法，在Engine被初始化的时候initialize方法将被调用，args中就是执行Engine的相应参数的JSON数据；

`JSONObject exec(AGCore core, Map<String, ArbitraryGenProcessor> processors, JSONObject args)`方法是Engine的逻辑代码，在这里实现该Engine提供的功能及能力；

`void onError(int errorCode, String message)`方法是用于处理在执行该Engine时出现的异常的。


## 发布扩展包

只需要将ArbitraryGenEngine接口实现类TestEngine打包到jar文件即可，本示例使用的是[arbitrarygen-demo-externalengine](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalengine)工程，编出来的包是ArbitraryGen/arbitrarygen-demo-externalengine.jar。


## 在项目中使用扩展包

### 配置

```gradle
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"
    // external engine argument
    engine {
        // external jar and class of customize engine
        extension {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-engine.jar"
            tClass "cc.suitalk.tools.arbitrarygen.demo.TestEngine"
        }
        // example engine
        testEngine {
            enable false
            map {
                test 1
            }
        }
    }
}
```

在参数配置中，所有的扩展ArbitraryGenEngine的参数配置都被放在`engine`节点之中，engine中有一个必填字段extension，用于指定动态引入的Engine的jar文件和class。

仔细观察，会发现engine下有一个testEngine节点，这里是因为我们在实现TestEngine接口是getName()中返回的就是"testEngine"，也就是说扩展的ArbitraryGenEngine可以在engine节点下按照这个规则自定义自己的参数字段和数据。

### 如何使用定制的Engine？

ArbitraryGenEngine是可以在ArbitraryGen初始化完成后，在执行阶段，会自动被执行的，这个是ArbitraryGenEngine区别于ArbitraryGenProcessor的一大特性。


开发者可以参考上面流程自行实现定制Engine。更多扩展能力请移步[wiki首页](https://github.com/AlbieLiang/ArbitraryGen/wiki#%E6%89%A9%E5%B1%95)