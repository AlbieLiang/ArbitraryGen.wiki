#### 在Android Studio或Gradle环境下，有如下环境变量可使用：

| 变量名 | 含义 | 数据类型 |
| :---: | ----- | :---: |
| buildDir | project构建目录 | String |
| project.name | 当前project名字 | String |
| project.projectDir | 当前project目录 | String |
| project.rootDir | 项目根目录 | String |


#### 在Eclipse或ant编译环境下，可以自由配置环境变量，demo工程中配置如下：

```json
{
    buildDir : "gen",
    project : {
        name : "arbitrarygen-demo-antbuild",
        projectDir : ".",
        rootDir : ".."
    }
}
```
与Gradle环境下配置的一致，使用者如果需要配置更多的环境变量，可以直接在环境变量的json文件中自行配置。
