根据XML格式数据源生成Java代码是ArbitraryGen的一个基本能力，如果在没有任何的扩展情况下使用这个能力，并不是我们所推荐的。

下面我们先讲述下如何使用ArbitraryGen通过XML数据源生成Java代码。

### ArbitraryGen参数配置

在ArbitraryGen的通用参数配置中配置XML格式文件的后缀名，如示例中配置了"xml","db","greendao", "event"四个后缀命名。

```
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"
    general {
        enable true
        // suffix list
        format "xml","db","greendao", "event" // Use XML format parser.
    }
}
```
ArbitraryGen将会扫描${project.projectDir.absolutePath}/ag-datasrc这个目录下，所有满足general.format中配置的后缀的文件，并交予ArbitraryGen的默认源数据Parser解析并由默认的Converter转换成Java代码。

### 编辑XML文件
```
<?xml version="1.0" encoding="UTF-8"?>
<RootNode package="cc.suitalk.arbitrarygen.demo.xmlparser">

    <xml name="XmlTest"  final="false" parent="Object" interfaces="Serializable" 
        import="java.lang.String,java.io.Serializable">

        <field name="name" type="String" default="null"/>
        <field name="type" type="int" default="0"/>
        <field name="data" type="Data" default="new Data()"/>
        <method name="TestMethod" />
        <method name="getName" type="String">
            <arg name="name" type="String"></arg>
            <block>this.name = name;</block>
            <result>name</result>
        </method>
        <Data static="true" final="true">
            <field name="errCode" type="int"/>
        	<field name="errType" type="int" default="0"/>
        </Data>
    </xml>
</RootNode>
```

生成的代码如下：

```
package cc.suitalk.arbitrarygen.demo.xmlparser;

import java.lang.String;
import java.io.Serializable;

public class XmlTest extends Object implements Serializable {
	public String name = null;
	public int type = 0;
	public Data data = new Data();
	public void TestMethod() {
	}
	public String getName(String name) {
		this.name = name;;
		return name;
	}
	public static final class Data {
		public int errCode;
		public int errType = 0;
	}
}
```
