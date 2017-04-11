【本文中所使用的示例代码均来自demo工程[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)】

ArbitraryGen的基本功能引擎中提供了[SourceFileParser的可扩展接口](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89SourceFileParser)，为了满足使用默认支持的数据源（XML格式）生成Java代码的需求，ArbitraryGen提供了一个SourceFileParser接口的实现DefaultParser。

DefaultParser将代码生成的流程分成了三步：
1. __解析数据源，得到相应的RawTemplate（描述数据源信息的结构体）对象；__
2. __将RawTemplate对象转换成TypeDefineCodeBlock（描述Java类定义的结构体）；__
3. __将TypeDefineCodeBlock转成Java代码，并输出文件；__


## 添加arbitrarygen-sdk依赖
```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'cc.suitalk.tools:arbitrarygen-sdk:+'
}
```

## 实现CustomizeParser接口

```java
package cc.suitalk.tools.arbitrarygen.demo;

import java.io.File;
import java.util.List;

import cc.suitalk.arbitrarygen.extension.CustomizeParser;
import cc.suitalk.arbitrarygen.template.RawTemplate;
import cc.suitalk.arbitrarygen.utils.Log;
import cc.suitalk.arbitrarygen.utils.XmlUtils;

public class ExternalTemplateParser  implements CustomizeParser {

	private static final String TAG = "AG.demo.ExternalTemplateParser";

	@Override
	public boolean canParse(String suffix) {
		return "ext".equalsIgnoreCase(suffix);
	}

	@Override
	public List<RawTemplate> parse(File file) {
		if (file == null || !file.exists() || !file.isFile()) {
			Log.e(TAG, "The file is null or do not exists or isn't a file.");
			return null;
		}
		return XmlUtils.getXmlNotes(file);
	}

}
```

其中`boolean canParse(String suffix)`方法用于判断该CustomizeParser接口实现是否能处理suffix指定的后缀（示例中是“ext”后缀）的文件格式，若返回true，则`List<RawTemplate> parse(File file)`方法将被执行。

上面的示例调用了sdk中提供的XML解析工具XmlUtils，直接解析得到RawTemplate的列表，若要实现对其它格式文件的解析，可以自行实现。


## 实现CustomizeConverter接口

```java
package cc.suitalk.tools.arbitrarygen.demo;

import java.util.Map;

import cc.suitalk.arbitrarygen.block.TypeDefineCodeBlock;
import cc.suitalk.arbitrarygen.core.ContextInfo;
import cc.suitalk.arbitrarygen.core.TemplateConstants;
import cc.suitalk.arbitrarygen.extension.CustomizeConverter;
import cc.suitalk.arbitrarygen.template.RawTemplate;
import cc.suitalk.arbitrarygen.utils.AnalyzerHelper;

/**
 * 
 * @author AlbieLiang
 * 
 */
public class ExternalTemplateConverter implements CustomizeConverter {

	private static final String TAG_NAME = "Ext";

	public ExternalTemplateConverter() {
	}

	@Override
	public TypeDefineCodeBlock convert(ContextInfo contextInfo, RawTemplate rawTemplate) {
		if (rawTemplate == null) {
			return null;
		}
		doAttachDefaultValues(rawTemplate);
		return AnalyzerHelper.createTypeDefineCodeBlock(rawTemplate);
	}

	private void doAttachDefaultValues(RawTemplate rawTemplate) {
		Map<String, String> attrs = rawTemplate.getAttributes();
		String name = attrs.get(TemplateConstants.TEMPLATE_KEYWORDS_NAME);
		attrs.put(TemplateConstants.TEMPLATE_KEYWORDS_NAME, name + TAG_NAME);
		attrs.put(TemplateConstants.TEMPLATE_KEYWORDS_PARENT, "Object");
	}

	@Override
	public boolean canConvert(RawTemplate template) {
		return template != null && TAG_NAME.equalsIgnoreCase(template.getName());
	}
}
```

其中`boolean canConvert(RawTemplate template)`方法用于判断该CustomizeConverter接口实现是否能处理该RawTemplate对象，如果能处理（返回true），则`TypeDefineCodeBlock convert(ContextInfo contextInfo, RawTemplate rawTemplate)`方法将被执行，并返回处理后得到的TypeDefineCodeBlock对象。

上面的示例中ExternalTemplateConverter只处理RawTemplate的name是“Ext”的对象，将RawTemplate对象的parent设置成Object，将类名拼上后缀“Ext”。

## 发布扩展包

这里比较简单，只需要将上面的实现CustomizeParser接口实现类ExternalTemplateParser和CustomizeConverter接口实现类ExternalTemplateConverter打包成jar文件即可，本示例使用的是[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)工程，编出来的包是ArbitraryGen/arbitrarygen-demo-wrapper.jar。

## 在项目中使用扩展包

### 配置
```gradle
apply plugin: 'arbitrarygen'
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    general {
        enable true
        // suffix list
        format "xml","db","ext", "event" // Use XML format parser.
        extension {
            // jar list
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            // class list
            tClass "cc.suitalk.tools.arbitrarygen.demo.ExternalTemplateConverter",
                    "cc.suitalk.tools.arbitrarygen.demo.ExternalTemplateWrapper"
        }
    }
}
```
上面配置了能扫描的后缀名，包括了我们刚刚实现的自定ExternalTemplateParser支持的“ext”，同时引入了编出来的arbitrarygen-demo-wrapper.jar包，并指定了需动态加载的class名。

### 添加external.ext数据源文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Externals package="cc.suitalk.arbitrarygen.demo.extension">

    <Ext name="ExternalDirector" >
        <field name="name" type="String" default="null"/>
    </Ext>
</Externals>
```

接下来只要build一下就可以下面生成出来的代码了

```java
package cc.suitalk.arbitrarygen.demo.extension;

public class ExternalDirectorExt extends Object {
	public String name = null;
}
```

开发者可以参考上面流程自行实现定制代码生成能力。更多扩展能力请移步[wiki首页](https://github.com/AlbieLiang/ArbitraryGen/wiki#%E6%89%A9%E5%B1%95)