【本文中所使用的示例代码均来自demo工程[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)】

在学习如何扩展TemplateWrapper接口之前，建议首先了解一下《[自定义CustomizeParser和CustomizeConverter](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89CustomizeParser%E5%92%8CCustomizeConverter)》


ArbitraryGen的基本功能引擎中提供了[SourceFileParser的可扩展接口](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89SourceFileParser)，为了满足使用默认支持的数据源（XML格式）生成Java代码的需求，ArbitraryGen提供了一个SourceFileParser接口的实现DefaultParser。

DefaultParser将代码生成的流程分成了三步：
1. __解析数据源，得到相应的RawTemplate（描述数据源信息的结构体）对象；__
2. __将RawTemplate对象转换成TypeDefineCodeBlock（描述Java类定义的结构体）；__
3. __将TypeDefineCodeBlock转成Java代码，并输出文件；__

TemplateWrapper接口抽象出来是用于对RawTemplate和TypeDefineCodeBlock进行包装的，从而做到代码生成逻辑的定制。下面用示例的方式简要介绍下TemplateWrapper接口的扩展实现及使用。

## 添加arbitrarygen-sdk依赖
```gradle
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'cc.suitalk.tools:arbitrarygen-sdk:+'
}
```

## 实现TemplateWrapper接口

```java
package cc.suitalk.tools.arbitrarygen.demo;

import java.util.List;

import cc.suitalk.arbitrarygen.base.Session;
import cc.suitalk.arbitrarygen.block.ConstructorMethodCodeBlock;
import cc.suitalk.arbitrarygen.block.FieldCodeBlock;
import cc.suitalk.arbitrarygen.block.MethodCodeBlock;
import cc.suitalk.arbitrarygen.block.TypeDefineCodeBlock;
import cc.suitalk.arbitrarygen.core.ContextInfo;
import cc.suitalk.arbitrarygen.core.KeyWords;
import cc.suitalk.arbitrarygen.core.TemplateConstants;
import cc.suitalk.arbitrarygen.extension.TemplateWrapper;
import cc.suitalk.arbitrarygen.model.DefaultKeyValuePair;
import cc.suitalk.arbitrarygen.statement.NormalStatement;
import cc.suitalk.arbitrarygen.template.FastAssignRawTemplate;
import cc.suitalk.arbitrarygen.template.RawTemplate;
import cc.suitalk.arbitrarygen.utils.TemplateAttributeHelper;
import cc.suitalk.arbitrarygen.utils.Util;

/**
 * 
 * @author AlbieLiang
 *
 */
public class EventTemplateWrapper implements TemplateWrapper {

	private static final String TAG = "AG.EventTemplateWrapper";
	private static final String TAG_NAME = "Event";
	private Session session;

	public EventTemplateWrapper() {
		session = new Session();
		session.Token = TAG.hashCode();
	}

	@Override
	public boolean doWrap(ContextInfo contextInfo, RawTemplate template) {
		if (template != null && TAG_NAME.equalsIgnoreCase(template.getName())) {
			TemplateAttributeHelper.setAttribute(template, TemplateConstants.TEMPLATE_KEYWORDS_PARENT, "IEvent");
			String name = template.getAttributes().get(TemplateConstants.TEMPLATE_KEYWORDS_NAME);
			TemplateAttributeHelper.appendAttribute(template, TemplateConstants.TEMPLATE_KEYWORDS_NAME, TAG_NAME);
			TemplateAttributeHelper.appendAttribute(template, TemplateConstants.TEMPLATE_KEYWORDS_IMPORT,
					"cc.suitalk.arbitrarygen.demo.event.IEvent", KeyWords.V_JAVA_KEYWORDS_SIGN_COMMA);
			// Add a field
			FastAssignRawTemplate fart = new FastAssignRawTemplate(KeyWords.V_JAVA_KEYWORDS_PUBLIC, true, true,
					KeyWords.V_JAVA_KEYWORDS_DATA_BASE_TYPE_STRING, "ID");
			fart.setAttrDefault("\"" + name + "\"").setName(TemplateConstants.TEMPLATE_KEYWORDS_FIELD);
			List<RawTemplate> elements = template.getElements();
			elements.add(fart);
			// Assign session token.
			template.Token = session.Token;
			return true;
		}
		return false;
	}

	@Override
	public boolean doWrap(ContextInfo contextInfo, TypeDefineCodeBlock codeBlock) {
		if (codeBlock != null && codeBlock.Token == session.Token) {//
			for (int i = 0; i < codeBlock.countOfTypeDefCodeBlocks(); i++) {
				TypeDefineCodeBlock ct = codeBlock.getTypeDefCodeBlock(i);
				if (KeyWords.V_JAVA_KEYWORDS_CLASS.equals(ct.getType().genCode(""))) {
					FieldCodeBlock field = new FieldCodeBlock();
					field.setName(Util.changeFirstChatToLower(ct.getName()));
					field.setType(ct.getName());
					field.setDefault(KeyWords.V_JAVA_KEYWORDS_NEW + " " + ct.getName().getName() + "()");
					ct.setIsStatic(true);
					ct.setIsFinal(true);
					codeBlock.addField(field);
				}
			}
			MethodCodeBlock t = new ConstructorMethodCodeBlock(codeBlock, new DefaultKeyValuePair("callback", "ICallback"));
			t.addStatement(new NormalStatement("this.callback = callback"));
			codeBlock.addMethod(t);

			t = new ConstructorMethodCodeBlock(codeBlock);
			t.addStatement(new NormalStatement("id = ID"));
			codeBlock.addMethod(t);
			codeBlock.setIsFinal(true);
			return true;
		}
		return false;
	}
}
```

TemplateWrapper中有两个接口，其中`boolean doWrap(ContextInfo contextInfo, RawTemplate template)`是对RawTemplate进行包装处理的接口方法，`boolean doWrap(ContextInfo contextInfo, TypeDefineCodeBlock codeBlock)`则是对TypeDefineCodeBlock进行包装处理的接口方法，两个方法的返回值决定了“包装”处理是否是“截断”的（return true），如果是“截断”则不会再将该RawTemplate或TypeDefineCodeBlock对象实例交予下一个TemplateWrapper接口实现对象处理了。

本示例扩展代码中只对"Event".equalsIgnoreCase(RawTemplate.getName())的进行处理，上面的逻辑比较简单就不再详细解释每一行代码的作用了，下面我们看下上面的扩展给代码生成带来了多大的便捷。

## 发布扩展包

只需要将上面的TemplateWrapper接口实现类EventTemplateWrapper打包成jar文件即可，本示例使用的是[arbitrarygen-demo-externalwrapper](https://github.com/AlbieLiang/ArbitraryGen/tree/master/arbitrarygen-demo-externalwrapper)工程，编出来的包是ArbitraryGen/arbitrarygen-demo-wrapper.jar。

## 配置
```gradle
apply plugin: 'arbitrarygen'
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    general {
        enable true
        // suffix list
        format "event" // Use XML format parser.
        extension {
            // jar list
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            // class list
            tClass "cc.suitalk.tools.arbitrarygen.demo.EventTemplateWrapper"
        }
    }
}
```
上面配置了扫描文件后缀名“event”，同时引入了编出来的arbitrarygen-demo-wrapper.jar包，并指定了需动态加载的class名。

## 添加events.event数据源文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Events package="cc.suitalk.arbitrarygen.demo.event">
    <event name="Default" >
        <field name="name" type="String" default="null"/>
    </event>
</Events>
```

接下来build一下就可以下面生成出来的代码了

```java
package cc.suitalk.arbitrarygen.demo.event;

import cc.suitalk.arbitrarygen.demo.event.IEvent;

public final class DefaultEvent extends IEvent {
	public String name = null;
	public static final String ID = "Default";
	public DefaultEvent(ICallback callback) {
		this.callback = callback;
	}
	public DefaultEvent() {
		id = ID;
	}
}
```

开发者可以参考上面流程自行实现定制代码生成能力。更多扩展能力请移步[wiki首页](https://github.com/AlbieLiang/ArbitraryGen/wiki#%E6%89%A9%E5%B1%95)