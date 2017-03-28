首先我们先简单讲下SourceFileParser到底是什么，接下来将如何扩展。


扩展demo工程是[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)，下面的代码都可以在这里面找到。


### SourceFileParser是什么？

SourceFileParser是基础功能模块引擎（DefaultAGEngine）中的一个可扩展接口，如果开发者想使用ArbitraryGen支持的数据格式以外的数据源，或需要对某些特殊的数据格式数据源进行定制处理，都可以扩展实现SourceFileParser，并在ArbitraryGen中配置，即可在运行时动态加载到ArbitraryGen中了。

#### SourceFileParser接口定义如下：
```
package cc.suitalk.arbitrarygen.extension;

import java.io.File;

/**
 * Created by AlbieLiang on 16/10/28.
 */
public interface SourceFileParser<InputType, ResultType> {

    boolean match(String suffix);

    ResultType parse(InputType args, File file);
}
```

其中boolean match(String suffix)方法用于决定该SourceFileParser实现是否支持suffix对应文件后缀的数据源，若该方法返回true，在ResultType parse(InputType args, File file)方法将被调用，这样自定义的SourceFileParser逻辑编被执行了。

### 如何自定义扩展SourceFileParser实现？

因为SourceFileParser接口是对外可扩展接口，所以我们需要引入ArbitraryGen的sdk，所以需要在module中添加arbitrarygen-sdk依赖

#### 添加arbitrarygen-sdk依赖
```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'cc.suitalk.tools:arbitrarygen-sdk:2.0.5'
}
```

#### 实现SourceFileParser接口
```
package cc.suitalk.tools.arbitrarygen.demo.greendao;

import net.sf.json.JSONObject;

import java.io.File;

import cc.suitalk.arbitrarygen.core.ArgsConstants;
import cc.suitalk.arbitrarygen.extension.SourceFileParser;
import cc.suitalk.arbitrarygen.utils.Log;

/**
 * Created by AlbieLiang on 16/11/6.
 */
public class GreenDaoParser implements SourceFileParser<JSONObject, JSONObject> {

    private static final String TAG = "AG.GreenDaoParser";

    @Override
    public boolean match(String suffix) {
        return "greendao".equalsIgnoreCase(suffix);
    }

    @Override
    public JSONObject parse(JSONObject args, File file) {
        Log.i(TAG, "parse greendao file(%s)", file);
        String destDir = args.optString(ArgsConstants.EXTERNAL_ARGS_KEY_DEST_DIR);
        GreenDaoGenerator.doGen(file.getAbsolutePath(), destDir);
        return null;
    }
}
```
目前SourceFileParser接口只接受泛型入参是<JSONObject, JSONObject>的Parser实现类，后期会再考虑这个接口的设计。

上面的示例中接受处理后缀为`greendao`的源数据文件。

实现了SourceFileParser接口，只需要把包含接口实现的代码编成jar包（arbitrarygen-demo-wrapper.jar），即可在需要使用这一扩展的项目中使用了。

#### 配置使用扩展jar包
```
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    general {
        enable true
        // suffix list
        format "xml","db","greendao", "event" // Use XML format parser.
        parser {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            tClass "cc.suitalk.tools.arbitrarygen.demo.greendao.GreenDaoParser"
        }
    }
}
```
上面配置了基本功能引擎中支持的format中包括了"greendao"，并且在parser中配置了刚刚我们打包出来的jar包（arbitrarygen-demo-wrapper.jar），同时配置了需要动态加载的SourceFileParser接口自定义实现GreenDaoParser类。


这样自定义SourceFileParser就算完成了，若想自定义扩展更多的功能，可以参考上面的流程自定义实现，欢迎提交通用的自定SourceFileParser实现。

