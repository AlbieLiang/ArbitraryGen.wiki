首先我们先看下ArbitraryGen里面都有哪些参数配置：

```gradle
arbitraryGen {
    templateDir "${project.rootDir.getAbsolutePath()}/ArbitraryGen/template-libs"
    srcDir "${project.projectDir.absolutePath}/ag-datasrc"
    destDir "$buildDir/generated/source/ag-gen"

    logger {
        debug true
        toFile true
        printTag true
        path "$buildDir/outputs/logs/ag.log"
    }

    statistic {
        toFile true
        path "$buildDir/outputs/logs/ag.statistic"
    }

    general {
        enable true
        // suffix list
        format "xml","db","greendao", "event" // Use XML format parser.
        parser {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            tClass "cc.suitalk.tools.arbitrarygen.demo.greendao.GreenDaoParser"
        }
        extension {
            // jar list
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            // class list
            tClass "cc.suitalk.tools.arbitrarygen.demo.ExternalTemplateConverter",
                    "cc.suitalk.tools.arbitrarygen.demo.EventTemplateWrapper",
                    "cc.suitalk.tools.arbitrarygen.demo.ExternalTemplateWrapper",
                    "cc.suitalk.tools.arbitrarygen.demo.greendao.GreenDaoConverter"
        }
    }

    scriptEngine {
        enable true
        format "e"
    }

    javaCodeEngine {
        enable true
        rule "${project.projectDir.absolutePath}/src/main/java/*.java"
        ruleFile "${project.projectDir.absolutePath}/ag-datasrc/parse-project.rule"

        // external jar and class of customize type-define wrapper or customize annotation processor
        extension {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-wrapper.jar"
            // customize annotation processor
            pClass "cc.suitalk.tools.arbitrarygen.demo.processor.TestAGAnnotationProcessor"
        }
    }

    // external engine argument
    engine {
        // external jar and class of customize engine
        extension {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-engine.jar"
            tClass "cc.suitalk.tools.arbitrarygen.demo.TestEngine"
        }
        // example engine
        testEngine {
            enable false
            map {
                test 1
            }
        }
    }

    // external processor argument
    processor {
        // external jar and class of customize engine
        extension {
            jar "${project.rootDir.getAbsolutePath()}/ArbitraryGen/arbitrarygen-demo-engine.jar"
            tClass "cc.suitalk.tools.arbitrarygen.demo.TestProcessor"
        }
        // example processor
        testProcessor {
            message "do smothing"
        }
    }

}
```

下面我们一一列出每个参数的意义：

### 必要参数（必填）：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __templateDir__ | 模板目录 | String |
| __srcDir__ | 数据源目录 | String |
| __destDir__ | 存放生成代码的目标目录 | String |

### 日志输出参数：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __logger.debug__ | 是否debug模式，debug模式将输出log到控制台 | Boolean |
| __logger.toFile__ | 是否将log输出到文件中 | Boolean |
| __logger.printTag__ | 是否打印TAG | Boolean |
| __logger.path__ | log文件路径 | String |

### 统计日志参数：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __statistic.toFile__ | 是否将log输出到文件中 | Boolean |
| __statistic.path__ | 统计数据文件路径 | String |

### 基本功能参数：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __general.enable__ | 是否开启AG基本生成代码能力 | Boolean |
| __general.format__ | 基本代码生成模块处理的文件后缀 | String Array |
| __general.parser__ | 自定义的数据源解析器 | Object |
| __general.parser.jar__ | 自定义的数据源解析处理器，引入的外部扩展jar包 | String Array |
| __general.parser.tClass__ | 自定义的数据源解析处理器，需要动态加载的目标Class | String Array |
| __general.extension__ | 自定义扩展，包括CustomizeParser、CustomizeConverter和TemplateWrapper | Object |
| __general.extension.jar__ | 自定义扩展，引入的外部扩展jar包 | String Array |
| __general.extension.tClass__ | 自定义扩展，需要动态加载的目标Class | String Array |

### 脚本引擎参数：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __scriptEngine.enable__ | 是否开启脚本引擎 | Boolean |
| __scriptEngine.format__ | 脚本引擎能处理的文件后缀 | String Array |

### Java代码解析引擎参数：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __javaCodeEngine.enable__ | 是否开启Java代码解析引擎 | Boolean |
| __javaCodeEngine.rule__ | 引擎处理的Java文件集的扫描规则 | String |
| __javaCodeEngine.ruleFile__ | 引擎处理的Java文件集的扫描规则文件 | String |
| __javaCodeEngine.extension__ | 自定扩展，包括TypeDefineWrapper和AGAnnotationProcessor | Object |
| __javaCodeEngine.extension.jar__ | 自定扩展，引入的外部扩展jar包 | String Array |
| __javaCodeEngine.extension.tClass__ | 自定扩展，需要动态加载的目标Class | String Array |

### 自定义扩展Engine和Processor参数：
|     字段     |    描述     |  数据类型  |
|  :--------:  |  --------  |  :-----:  |
| __engine.extension__ | [自定义扩展Engine](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89ArbitraryGenEngine) | Object |
| __processor.extension__ | [自定义扩展Processor](https://github.com/AlbieLiang/ArbitraryGen/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89ArbitraryGenProcessor) | Object |