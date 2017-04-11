


在Eclipse中引入ArbitraryGen稍微比在[Android Studio中引入ArbitraryGen](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E5%9C%A8Android-Studio%E9%A1%B9%E7%9B%AE%E4%B8%AD%E5%BC%95%E5%85%A5ArbitraryGen)麻烦一点，由于ArbitraryGen终究是一个可运行的jar文件，所以我们需要给它写一个ant脚本并配置ant builder即可。


## 下载ArbitraryGen 的jar文件

我们可以到[https://bintray.com/albieliang/maven/arbitrarygen](https://bintray.com/albieliang/maven/arbitrarygen)上下载最新版本的arbitrarygen.jar文件，或者也可以直接通过直接编译arbitrarygen-main工程而得到最新的jar包。

## 配置

我们现在Eclipse工程目录下创建一个ag-libs目录（可选），我们将下载回来的jar包粘贴到这个目录下，重命名为ArbitraryGen.jar。

接下来我们需要给Eclipse工程配置一下ant builder，（配置路径：`Eclipse Properties->Builders`）

在配置ant builder前，我们需要编写ant编译脚本，我们可以到ArbitraryGen项目中拷贝`ArbitraryGen/usage-chatter/ant-script.xml`到Eclipse项目当中，根据具体情况配置ant脚本

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project name="ArbitraryGenTask" default="ag" >
    
    <target name="ag" >

        <java jar="./ag-libs/ArbitraryGen.jar" fork="true">
            <arg value="enable:true" />
            <arg value="argJsonPath:ag-libs/build-args.json" />
            <arg value="envArgJsonPath:ag-libs/build-env-args.json" />
        </java>
    </target>
</project>
```
脚本中的envArgJsonPath和argJsonPath分别用于配置ArbitraryGen的运行的必要环境变量和运行参数

下面贴上必要的参数配置：
### build-args.json文件内容
```json
{
    templateDir : "${project.projectDir}/ag-libs/template-libs",
    srcDir : "${project.projectDir}/ag-datasrc",
    destDir : "${buildDir}",

    logger : {
        debug : true,
        toFile : true,
        printTag : true,
        path : "${project.projectDir}/ag-logs/ag.log"
    }
}
```
### build-env-args.json文件内容
```json
{
    buildDir : "gen",
    project : {
        name : "arbitrarygen-demo-antbuild",
        projectDir : ".",
        rootDir : ".."
    }
}
```

详细配置请参考[arbitrarygen-demo-antbuild](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-antbuild)

