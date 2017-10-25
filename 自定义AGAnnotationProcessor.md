【本文中所使用的示例代码均来自demo工程[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)】

AGAnnotationProcessor接口是与APT中的中的javax.annotation.processing.AbstractProcessor接口是类似的，由ArbitraryGen提供满足在编译前期做类似APT的代码生成能力。AbstractAGAnnotationProcessor是AGAnnotationProcessor的一个抽象实现类，提供了通过注解@AGSupportedAnnotationTypes来快速指定该AnnotationProcessor所支持的Annotation类型。


## 添加arbitrarygen-sdk依赖
```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'cc.suitalk.tools:arbitrarygen-sdk:+'
}
```

## 实现AGAnnotationProcessor接口

```java
package cc.suitalk.tools.arbitrarygen.demo.processor;

import net.sf.json.JSONObject;

import java.io.File;
import java.util.HashSet;
import java.util.Set;

import cc.suitalk.arbitrarygen.base.BaseStatement;
import cc.suitalk.arbitrarygen.base.JavaFileObject;
import cc.suitalk.arbitrarygen.block.TypeDefineCodeBlock;
import cc.suitalk.arbitrarygen.expression.ReferenceExpression;
import cc.suitalk.arbitrarygen.extension.AGAnnotationProcessor;
import cc.suitalk.arbitrarygen.extension.CustomizeGenerator;
import cc.suitalk.arbitrarygen.extension.annotation.ArbitraryGenTask;
import cc.suitalk.arbitrarygen.extension.annotation.Keep;
import cc.suitalk.arbitrarygen.extension.annotation.RunInMainThread;
import cc.suitalk.arbitrarygen.extension.annotation.RunInWorkerThread;
import cc.suitalk.arbitrarygen.gencode.CodeGenerator;
import cc.suitalk.arbitrarygen.gencode.GenCodeTaskInfo;
import cc.suitalk.arbitrarygen.model.TypeName;
import cc.suitalk.arbitrarygen.protocol.EnvArgsConstants;
import cc.suitalk.arbitrarygen.utils.FileOperation;
import cc.suitalk.arbitrarygen.utils.Log;
import cc.suitalk.arbitrarygen.utils.Util;

/**
 * Created by AlbieLiang on 16/11/12.
 */
public class TestAGAnnotationProcessor implements AGAnnotationProcessor {

    private static final String TAG = "AG.TestAGAnnotationProcessor";

    private Set<String> mSupportedAnnotationTypes;

    @Override
    public Set<String> getSupportedAnnotationTypes() {
        if (mSupportedAnnotationTypes == null) {
            mSupportedAnnotationTypes = new HashSet<>();
            mSupportedAnnotationTypes.add(RunInMainThread.class.getSimpleName());
            mSupportedAnnotationTypes.add(RunInWorkerThread.class.getSimpleName());
            mSupportedAnnotationTypes.add(Keep.class.getSimpleName());
        }
        for (String type : mSupportedAnnotationTypes) {
            Log.v(TAG, "support annotation type : %s", type);
        }
        return mSupportedAnnotationTypes;
    }

    @Override
    public boolean process(JSONObject env, JavaFileObject fileObject, TypeDefineCodeBlock typeDefineCodeBlock,
                           Set<? extends BaseStatement> containsSpecialAnnotationStatements) {
        if (typeDefineCodeBlock.getAnnotation(ArbitraryGenTask.class.getSimpleName()) == null) {
            return false;
        }
        final String outputDir = env.optString(EnvArgsConstants.KEY_INPUT_DIR);
        final String pkg = env.optString(EnvArgsConstants.KEY_PACKAGE);
        String path = env.optString(EnvArgsConstants.KEY_FILE_PATH);
        final String parentDir = (new File(path)).getParent();

        if (Util.isNullOrNil(outputDir) || Util.isNullOrNil(pkg)) {
            Log.w(TAG, "process failed, outputDir or package is null or nil.");
            return false;
        }
        if (Util.isNullOrNil(parentDir)) {
            Log.w(TAG, "process failed, parent dir is null or nil.");
            return false;
        }
        // Do rename class
        renameTypeDefine(typeDefineCodeBlock);
        for (BaseStatement statement : containsSpecialAnnotationStatements) {
            Log.i(TAG, "process statement(hashCode : %s)", statement.hashCode());
        }

        // Do gen code
        JavaFileObject fObject = new JavaFileObject();
        fObject.addTypeDefineCodeBlock(typeDefineCodeBlock);
        fObject.setPackageStatement(fileObject.getPackageStatement());
        fObject.copyImports(fileObject);
        fObject.attachEnvironmentArgs(fileObject.getEnvironmentArgs());

        GenCodeTaskInfo taskInfo = new GenCodeTaskInfo();
        taskInfo.FileName = typeDefineCodeBlock.getName().getName();
        taskInfo.RootDir = parentDir;
        taskInfo.javaFileObject = fObject;
        // GenCode
        CustomizeGenerator generator = new CodeGenerator(fObject);
        Log.i(TAG, "genCode rootDir : %s, fileName : %s, suffix : %s", taskInfo.RootDir, taskInfo.FileName, taskInfo.Suffix);
        FileOperation.saveToFile(taskInfo, generator.genCode());
        return true;
    }

    private boolean renameTypeDefine(TypeDefineCodeBlock codeBlock) {
        if (codeBlock == null) {
            return false;
        }
        TypeName typeName = codeBlock.getName();
        if (typeName == null) {
            return false;
        }
        String name = typeName.getName();
        if (Util.isNullOrNil(name)) {
            return false;
        }
        ReferenceExpression expression = typeName.getNameRefExpression();
        if (expression == null) {
            return false;
        }
        expression.appendNode(Util.createKeyWord("$$Pyro"));
        return true;
    }
}
```

继承AbstractAGAnnotationProcessor可以让上面的代码变得更为简洁，代码如下：

```java
package cc.suitalk.tools.arbitrarygen.demo.processor;

import net.sf.json.JSONObject;

import java.io.File;
import java.util.Set;

import cc.suitalk.arbitrarygen.base.BaseStatement;
import cc.suitalk.arbitrarygen.base.JavaFileObject;
import cc.suitalk.arbitrarygen.block.TypeDefineCodeBlock;
import cc.suitalk.arbitrarygen.expression.ReferenceExpression;
import cc.suitalk.arbitrarygen.extension.CustomizeGenerator;
import cc.suitalk.arbitrarygen.extension.annotation.ArbitraryGenTask;
import cc.suitalk.arbitrarygen.extension.processoing.AGSupportedAnnotationTypes;
import cc.suitalk.arbitrarygen.extension.processoing.AbstractAGAnnotationProcessor;
import cc.suitalk.arbitrarygen.gencode.CodeGenerator;
import cc.suitalk.arbitrarygen.gencode.GenCodeTaskInfo;
import cc.suitalk.arbitrarygen.model.TypeName;
import cc.suitalk.arbitrarygen.protocol.EnvArgsConstants;
import cc.suitalk.arbitrarygen.utils.FileOperation;
import cc.suitalk.arbitrarygen.utils.Log;
import cc.suitalk.arbitrarygen.utils.Util;

/**
 * Created by AlbieLiang on 16/11/12.
 */
@AGSupportedAnnotationTypes(value = {"RunInMainThread", "RunInWorkerThread", "Keep"})
public class TestAbstractAGAnnotationProcessor extends AbstractAGAnnotationProcessor {

    private static final String TAG = "AG.TestAbstractAGAnnotationProcessor";

    @Override
    public boolean process(JSONObject env, JavaFileObject fileObject, TypeDefineCodeBlock typeDefineCodeBlock,
                           Set<? extends BaseStatement> containsSpecialAnnotationStatements) {
        if (typeDefineCodeBlock.getAnnotation(ArbitraryGenTask.class.getSimpleName()) == null) {
            return false;
        }
        final String outputDir = env.optString(EnvArgsConstants.KEY_INPUT_DIR);
        final String pkg = env.optString(EnvArgsConstants.KEY_PACKAGE);
        String path = env.optString(EnvArgsConstants.KEY_FILE_PATH);
        final String parentDir = (new File(path)).getParent();

        if (Util.isNullOrNil(outputDir) || Util.isNullOrNil(pkg)) {
            Log.w(TAG, "process failed, outputDir or package is null or nil.");
            return false;
        }
        if (Util.isNullOrNil(parentDir)) {
            Log.w(TAG, "process failed, parent dir is null or nil.");
            return false;
        }
        // Do rename class
        renameTypeDefine(typeDefineCodeBlock);
        for (BaseStatement statement : containsSpecialAnnotationStatements) {
            Log.i(TAG, "process statement(hashCode : %s)", statement.hashCode());
        }

        // Do gen code
        JavaFileObject fObject = new JavaFileObject();
        fObject.addTypeDefineCodeBlock(typeDefineCodeBlock);
        fObject.setPackageStatement(fileObject.getPackageStatement());
        fObject.copyImports(fileObject);
        fObject.attachEnvironmentArgs(fileObject.getEnvironmentArgs());

        GenCodeTaskInfo taskInfo = new GenCodeTaskInfo();
        taskInfo.FileName = typeDefineCodeBlock.getName().getName();
        taskInfo.RootDir = parentDir;
        taskInfo.javaFileObject = fObject;
        // GenCode
        CustomizeGenerator generator = new CodeGenerator(fObject);
        Log.i(TAG, "genCode rootDir : %s, fileName : %s, suffix : %s", taskInfo.RootDir, taskInfo.FileName, taskInfo.Suffix);
        FileOperation.saveToFile(taskInfo, generator.genCode());
        return true;
    }

    private boolean renameTypeDefine(TypeDefineCodeBlock codeBlock) {
        if (codeBlock == null) {
            return false;
        }
        TypeName typeName = codeBlock.getName();
        if (typeName == null) {
            return false;
        }
        String name = typeName.getName();
        if (Util.isNullOrNil(name)) {
            return false;
        }
        ReferenceExpression expression = typeName.getNameRefExpression();
        if (expression == null) {
            return false;
        }
        expression.appendNode(Util.createKeyWord("$$Albie"));
        return true;
    }
}
```

## 发布扩展包

只需要将上面的实现AGAnnotationProcessor接口实现类TestAGAnnotationProcessor和TestAbstractAGAnnotationProcessor打包成jar文件即可，本示例使用的是[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)工程，编出来的包是ArbitraryGen/arbitrarygen-demo-wrapper.jar。

## 在项目中使用扩展包

### 配置
```gradle
apply plugin: 'arbitrarygen'
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    javaCodeEngine {
        enable true
        ruleFile "${project.projectDir.absolutePath}/ag-datasrc/parse-project.rule"
        // rule "${project.projectDir.absolutePath}/src/main/java/cc/suitalk/arbitrarygen/demo/MainActivity.java"

        // external jar and class of customize type-define wrapper or customize annotation processor
        extension {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            // customize annotation processor
            pClass "cc.suitalk.tools.arbitrarygen.demo.processor.TestAGAnnotationProcessor",
                    "cc.suitalk.tools.arbitrarygen.demo.processor.TestAbstractAGAnnotationProcessor"
        }
    }
}
```

AGAnnotationProcessor自定义扩展参数配置是被配置在javaCodeEngine下的，ruleFile用于指定扫描文件的规则文件路径，rule用于指定扫描规则，extension节点下jar和pClass分别用于指定动态引入的jar包和需动态加载的Class。

### 扫描文件内容

```
@Author AlbieLiang
@Date current
@Root ${project.rootDir}
@Project ${project.name}
@Src src/main/java
cc/suitalk/arbitrarygen/demo/MainActivity.java
```

### 生成的文件

这里分别生成了两个文件arbitrarygen-demo/src/main/java/cc/suitalk/arbitrarygen/demo/MainActivity$$Pyro.java和arbitrarygen-demo/src/main/java/cc/suitalk/arbitrarygen/demo/MainActivity$$Pyro$$Albie.java，详细代码请看demo。



开发者可以参考上面流程自行实现定制代码生成能力。更多扩展能力请移步[wiki首页](https://github.com/AlbieLiang/ArbitraryGen/wiki#%E6%89%A9%E5%B1%95)
