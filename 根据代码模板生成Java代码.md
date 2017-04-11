在正式讲ArbitraryGen通过模板生成Java代码的功能使用之前，我们先了大致解一下它生成代码的流程。

ArbitraryGen通过模板生成代码的大致的处理流程是：ArbitraryGen将数据源转换成特定格式的数据注入到已经加载了模板的模板引擎中生成目标代码。


## 配置

根据上述的生成代码的基本流程，首先，我们需要配置数据源文件格式

```gradle
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    scriptEngine {
        enable true
        format "e"
    }
}
```

上述配置中配置了ArbitraryGen将扫描`${project.projectDir.absolutePath}/ag-datasrc`目录下的所有`.e`后缀的XML格式的文件用于作为代码生成的数据源。

## 数据源

ArbitraryGen中默认支持的数据源是XML格式的文件，上面的配置中配置的是“.e”后缀的XML格式文件

数据源示例文件内容：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Events
    package="cc.suitalk.arbitrarygen.demo.e"
    delegateTag="event-delegate"
    delegate="RxEventCollection"
    tag="event">

    <event name="DefaultEvent" >
        <field name="name" type="String" default="null"/>
    </event>

    <event name="TestEvent" final="true" parent="DefaultTestEvent">
        <field name="name" type="String" default="null"/>
        <field name="type" type="int" default="0"/>
        <data static="true" final="true">
            <field name="errCode" type="int"/>
        	<field name="errType" type="int" default="0"/>
        </data>
    </event>

    <event name="XmlThirdEvent">
        <data>
            <field name="errCode" type="int"/>
        	<field name="errType" type="int" default="0"/>
        </data>
    </event>
    <event name="XmlFourthEvent">
        <data>
            <field name="errCode" type="int">
                <constant name="ERR_CODE_NORMAL" value="0"/>
            </field>
        	<field name="errType" type="int" default="0">
                <constant name="ERR_TYPE_NORMAL" value="0"/>
                <constant name="ERR_TYPE_NET" value="1"/>
            </field>
        </data>
        <CallBack>
            <field name="trigger" type="String"/>
        </CallBack>
        <result>
            <field name="result" type="String"/>
        </result>
    </event>
</Events>
```
上述的数据源文件中，根节点的属性中的`package`是用于指定该数据源文件中生成的所有Java类的package，`delegateTag`指定用于处理该数据源文件的模板的“快照”，`delegate`用于指定了`delegateTag`将生成的文件名，`tag`则用于指定将被处理的一级子节点对应模板的“快照”。

注：“快照”与模板的映射关系由模板库目录下的`template-mapping.properties`指定


template-mapping.properties文件内容如下：

```properties
# The relationship mapping for template and tag
# 
# Just read hybrids generate code engine to know more.
# 
table=VigorDBItem.vigor-template
hybrid-table=VigorDBItem.hybrid-template
event=event.vigor-template
event-delegate=event-delegate.vigor-template
vigor-delegate=VDBInfoDelegate.vigor-template
```

## 模板

event.vigor-template模板文件：
```jsp
package <%=_package%>;

import cc.suitalk.event.rx.RxEvent;

public final class <%=_name%> extends RxEvent {
	public final static String ID = "AGEvent.<%=_name%>";
	
	<% for (var i = 0; this.data && i< data.length; i++) { var field = data[i];%>
		<% if (field.constant) { %>
			<% if (field.constant.length) { %>
			<% for (var k = 0; k < field.constant.length; k++) {var constant = field.constant[k];%>
				public final static <%=field._type%> <%=constant._name%> = <%=constant._value%>;
			<%}%>
			<%} else {%>
				public final static <%=field._type%> <%=field.constant._name%> = <%=field.constant._value%>;
			<%}%>
		<%}%>
	<%}%>
	<% for (var i = 0; this.result && i < result.length; i++) { var field = result[i];%>
		<% if (field.constant) {%>
			<% if (field.constant.length) {%>
			<% for (var k = 0; k < field.constant.length; k++) {var constant = field.constant[k];%>
				public final static <%=field._type%> <%=constant._name%> = <%=constant._value%>;
			<%}%>
			<%} else {%>
				public final static <%=field._type%> <%=field.constant._name%> = <%=field.constant._value%>;
			<%}%>
		<%}%>
	<%}%>

	<% if (this.data) {%>
		<% for (var i = 0; this.data && i < data.length; i++) { var field = data[i];%>
            <% if (field.constant) { %>
                /**
                 * The value can be :
                 *
                <% if (field.constant.length) { %>
                    <% for (var k = 0; k < field.constant.length; k++) {var constant = field.constant[k];%>
                        * {@link #<%=constant._name%>};
                    <%}%>
                <%} else {%>
                    * {@link #<%=field.constant._name%>};
                <%}%>
                */
            <%}%>
			public <%=field._type%> <%=field._name%><% if (field._default) {%> = <%=field._default%><%}%>;
		<%}%>
	<%}%>

	public <%=_name%>() {
	    this.action = ID;
	}
	public <%=_name%>(Callback callback) {
		this.action = ID;
		this.callback = callback;
	}

	<% if (this.result) {%>
	public Result result = new Result();
	public final static class Result {
		<% for (var i = 0; i < result.length; i++) { var field = result[i];%>
            <% if (field.constant) { %>
                /**
                 * The value can be :
                 *
                <% if (field.constant.length) { %>
                    <% for (var k = 0; k < field.constant.length; k++) {var constant = field.constant[k];%>
                        * {@link #<%=constant._name%>};
                    <%}%>
                <%} else {%>
                    * {@link #<%=field.constant._name%>};
                <%}%>
                */
            <%}%>
			public <%=field._type%> <%=field._name%><% if (field._default) {%> = <%=field._default%><%}%>;
		<%}%>
	}
	<%}%>
} 
```

event-delegate.vigor-template模板文件：
```jsp
package <%=_package%>;

/**
 * Generated by ScriptTemplateAGEngine.
 *
 * @author AlbieLiang
 *
 * @since <%var date = new Date();%><%=date.toLocaleDateString() + " " + date.toLocaleTimeString()%>
 */
public final class <%=_name%> {

	public final static String ID = "AGEvent.<%=_name%>";

	public static void logOutTestEvents() {
        <% if (this.event) {
            for (var i = 0; i < this.event.length; i++) {
                var item = this.event[i];%>
        // Event : <%= item._name%>
            <%}
        }%>
	}
} 
```
注：了解模板的使用，请移步[ArbitraryGen模板的使用](https://github.com/AlbieLiang/ArbitraryGen/wiki/ArbitraryGen%E6%A8%A1%E6%9D%BF%E7%9A%84%E4%BD%BF%E7%94%A8)

## 生成的代码

在ArbitraryGen中，delegate指定生成的文件我们称之为源数据文件的委派处理类，上述的示例中生成的委派处理类RxEventCollection.java只是一个示例，没有实质的代码逻辑，其生成的代码如下：

```java
package cc.suitalk.arbitrarygen.demo.e;

/**
 * Generated by ScriptTemplateAGEngine.
 *
 * @author AlbieLiang
 *
 * @since 2017-03-26 22:32:29
 */
public final class RxEventCollection {

	public final static String ID = "AGEvent.RxEventCollection";

	public static void logOutTestEvents() {
        
        // Event : DefaultEvent
            
        // Event : TestEvent
            
        // Event : XmlThirdEvent
            
        // Event : XmlFourthEvent
            
	}
}
```
上述示例中数据源文件生成的“Event”类有4个，分别是：DefaultEvent.java、TestEvent.java、XmlThirdEvent.java和XmlFourthEvent.java，下面指贴上生成出来的XmlFourthEvent.java文件代码，其它的3个文件，可以在demo程序中查看

XmlFourthEvent.java代码如下：
```java
package cc.suitalk.arbitrarygen.demo.e;

import cc.suitalk.event.rx.RxEvent;

public final class XmlFourthEvent extends RxEvent {
	public final static String ID = "AGEvent.XmlFourthEvent";
	
		public final static int ERR_CODE_NORMAL = 0;
		
		public final static int ERR_TYPE_NORMAL = 0;
			
		public final static int ERR_TYPE_NET = 1;
			
                /**
                 * The value can be :
                 *
                 * {@link #ERR_CODE_NORMAL};
                 */
		public int errCode;
            
                /**
                 * The value can be :
                 *
                 * {@link #ERR_TYPE_NORMAL};
                 * {@link #ERR_TYPE_NET};
                 */
		public int errType = 0;
		
	public XmlFourthEvent() {
	    this.action = ID;
	}
	public XmlFourthEvent(Callback callback) {
		this.action = ID;
		this.callback = callback;
	}

	public Result result = new Result();
	public final static class Result {
			public String result;
	}
}
```

注：如果数据源文件中的`delegateTag`或`delegate`为空的时候，将不生成委派类，上述介绍为模板功能的使用演示，使用者可以根据具体情况做相应的调整。