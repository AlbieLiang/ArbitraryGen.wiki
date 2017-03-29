ArbitraryGen的基本功能引擎中提供了[SourceFileParser的可扩展接口](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89SourceFileParser)，为了满足使用默认支持的数据源（XML格式）生成Java代码的需求，ArbitraryGen提供了一个SourceFileParser接口的实现DefaultParser。

DefaultParser将代码生成的流程分成了三步：
1. __解析数据源，得到相应的RawTemplate（描述数据源信息的结构体）对象；__
2. __将RawTemplate对象转换成TypeDefineCodeBlock（描述Java类定义的结构体）；__
3. __将TypeDefineCodeBlock转成Java代码，并输出文件；__