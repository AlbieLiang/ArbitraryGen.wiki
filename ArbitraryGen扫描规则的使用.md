ArbitraryGen扫描规则包括两类：1、单条扫描规则；2、扫描规则文件；

## 扫描规则（Rule）

扫描规则实际上是一个文件路径，这个路径中可以包含统配符“*”，当然也可以是一个全路径。

### 示例：

全路径示例：

```annotation
@ParseXmlRule(name = "vigorDefine", rule = "${project.projectDir}/ag-datasrc/tables.vigor-define")
```

带统配符示例：

```
@ParseJavaRule(name = "JsApiList", rule = "${project.projectDir}/src/main/java/cc/suitalk/arbitrarygen/demo/jsapi/*")
```

上面示例中注解中的rule字段的value用的就是扫描规则，但是上面的`${project.projectDir}`并不是扫描规则的内容，这个是引用了[ArbitraryGen中的环境变量](https://github.com/AlbieLiang/ArbitraryGen/wiki/ArbitraryGen%E4%B8%AD%E9%83%BD%E6%9C%89%E5%93%AA%E4%BA%9B%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F)，上面通配符将会匹配`${project.projectDir}/src/main/java/cc/suitalk/arbitrarygen/demo/jsapi/`路径下的所有文件。

## 扫描规则文件（RuleFile）

扫描规则文件是ArbitraryGen种自定义的一种可以包含多条扫描规则的文件格式，下面我们来详细了解一下RuleFile的格式和使用。

```
# Head of parse-project.rule
#
# @Author AlbieLiang
#
# @Date 2015-01-24
#
# Example :
# @Root D:/ # Root directory of the projects.
#
# @Project AutoGenCodeTest # Use absolute path or relative path, if relative path was chose that @Root should be set, 
#                          # otherwise current project directory will be used as root directory.(TODO)
#
# @Project-begin SomeProject # SomeProject begin and it must closed will the @Project-end tag. Detail define please reference
#                            # the tag @Project
# @Src src                   # The source folder(directory) name of the project, it can be repeated.
# @Src-dir cc/suitalk/generator/core                               # Define a source directory for parse. It just parse the source file of this directory.
# @Src-dir-recursion cc/suitalk/generator/core                     # Define a source directory for parse, the child directory of the
#                                                                  # source directory may work as a source directory.
# @Src-file cc/suitalk/arbitrarygen/core/ArbitraryGenEntrance.java # Define a source file for parse
#
# cc/suitalk/arbitrarygen/demo/*                          # A simple rule just like @Src-dir-recursion
# cc/suitalk/arbitrarygen/demo/*Func.java                 # A simple rule parts match
# cc/suitalk/arbitrarygen/demo/ArbitraryGenEntrance.java  # A simple rule just like @Src-file
# 
# 
# 
# 
# @Project-end               # the end tag for @Project-begin
#
#
# Add more rules here.
@Author AlbieLiang
@Date current
@Root ${project.rootDir}
@Project ${project.name}
@Src src/main/java
#cc/suitalk/arbitrarygen/demo/QQUserProtos.java
cc/suitalk/arbitrarygen/demo/MainActivity.java
#cc/suitalk/arbitrarygen/demo/*.java

@Project-begin ${project.name}
# cc/suitalk/arbitrarygen/demo/MainActivity.java
@Project-end
```
配置中的各字段及意义：

@Author ：作者

@Date ：时间日期

@Root ：项目根目录

@Project ：规则文件主project名

@Src ：数据源目录

@Src-dir ：扫描规则，扫描数据源目录下的@Src-dir配置的目录下所有的文件

@Src-dir-recursion ：扫描规则，扫描数据源目录下的@Src-dir-recursion配置的目录下所有的文件及其子目录中的所有文件

@Src-file ：扫描规则，扫描数据源目录下的@Src-file配置的文件




@Project-begin ：规则文件子project起始符

@Project-end ：规则文件子project结束符


“#”是单行注释符，其它单行非空串都是一条规则（rule）。
