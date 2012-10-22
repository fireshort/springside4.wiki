使用Maven的Archetype插件，可以基于Quickstart项目，创建自己的项目。    
确保support/maven-archetype中的内容已被install后，双击根目录中的generate-project.bat，交互输入如下信息：

1. 选择springside quickstart模板
1. groupId, 如com.mycompany
1. artifactId, 如myproject
1. version, 如1.0.0-SNAPSHOT
1. package，如com.mycompany.myproject， 注意此处最好是groupId+artifactId的组合，而不是默认的groupId.

最后再输入Quickstart模板两个特有的属性:

1. projectName，用于在页面上显示的title，如MyProject
1. tablePrefix，用于在数据库表中加上前缀，如my_

新项目就会生成在./genterated-projects里
