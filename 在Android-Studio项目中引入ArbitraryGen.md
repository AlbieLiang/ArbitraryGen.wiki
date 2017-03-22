在Android Studio中配置ArbitraryGen是一件非常简单的事情，只要完成下面几个步骤就可以成功将ArbitraryGen引入到你的Android Studio项目里面了。下面我们将以AS里面的Android项目配置作为示例。

#### 引入ArbitraryGen的Gradle插件

在项目根目录下的build.gradle文件中配置，引入ArbitraryGen Gradle插件
```
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:2.2.2'
        classpath 'cc.suitalk.tools:arbitrarygen-plugin:2.0.2'
    }
}
allprojects {
    repositories {
        jcenter()
    }
}
```

在项目中引入了ArbitraryGen的Gradle插件之后，就可以在项目的module中使用了

#### 在Module中使用ArbitraryGen

首先，我们需要在module的build.gradle文件中apply arbitrarygen插件，再配置好ArbitraryGen的参数就可以正常使用ArbitraryGen来生成代码了

首先，我们需要在module工程的build.gradle文件中通过`apply plugin: 'arbitrarygen'`声明使用ArbitraryGen插件，在配置ArbitraryGen相关参数就可以正常使用ArbitraryGen来生成代码了（可参考`ArbitraryGen/usage-chatter/gradle-script.gradle`文件或demo工程）
```
apply plugin: 'arbitrarygen'
android {
    sourceSets {
        main {
            java {
                srcDirs = ['src/main/java/', 'build/generated/source/ag-gen']
            }
        }
    }
}
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    logger {
        debug true
        logToFile true
        printTag true
        path "$buildDir/outputs/logs/ag.log"
    }
}
```
上述的配置指定了必填参数：

**templateDir：**模板库的路径

**srcDir：**数据源的路径

**destDir：**生成代码的目标路径

非必填参数：

**logger.path：**日志输出的文件路径

**logger.logToFile：**否需要输出文件

**logger.debug：**是否处于debug状态，debug状态下会将log输出到控制台

**logger.printTag：**是否输出TAG字段


这里只简单例举一少部分配置，更多配置，请移步 [ArbitraryGen参数配置详解](https://github.com/AlbieLiang/ArbitraryGen/wiki/ArbitraryGen%E5%8F%82%E6%95%B0%E9%85%8D%E7%BD%AE%E8%AF%A6%E8%A7%A3)

到此为止，我们已经把ArbitraryGen引入到你的Android Studio工程了，要了解更多使用请移步[wiki首页](https://github.com/AlbieLiang/ArbitraryGen/wiki)