在正式将ArbitraryGen通过模板生成Java代码的功能使用之前，我们先了大致解一下它生成代码的流程是怎样的。

ArbitraryGen通过模板生成代码的大致的处理流程是：ArbitraryGen将数据源转换成特定格式的数据注入到已经加载了模板的模板引擎中生成目标代码。


## 配置

根据上述的生成代码的基本流程，首先，我们需要配置数据源文件格式

```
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

```
<?xml version="1.0" encoding="UTF-8"?>
<Events
    package="cc.suitalk.arbitrarygen.demo.e"
    delegateTag="events"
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
上述的数据源文件中，根节点的属性中的`package`是用于指定该数据源文件中生成的所有Java类的package，`delegateTag`指定用于处理该数据源文件的模板的“快照”，`tag`则用于指定将被处理的一级子节点对应模板的“快照”。

注：“快照”与模板的映射关系由模板库目录下的`template-mapping.properties`指定


template-mapping.properties文件内容如下：

```
# The relationship mapping for template and tag
# 
# Just read hybrids generate code engine to know more.
# 
table=VigorDBItem.vigor-template
hybrid-table=VigorDBItem.hybrid-template
event=event.vigor-template
vigor-delegate=VDBInfoDelegate.vigor-template
```

## 模板

## 生成的代码

