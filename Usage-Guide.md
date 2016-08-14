### Usage
* 第一步: 首先点击左上角的Connections按钮新建数据库连接，在Connection Name输入框处填入一个好记的名字，比如mysql-local，然后其它字段像连接数据库一下，请参考如下图：
![](https://cloud.githubusercontent.com/assets/3505708/17646659/f6c37832-6205-11e6-9c4b-929bb5751f5a.jpg)
填好了所有字段可以先点击“Test Connection”看连接是否成功，如果成功保存连接则主界面左侧会生成一颗数据库连接数。

* 第二步: 双击刚刚保存的连接节点，然后再展开的所有表中双击选择你要生成代码的数据库表，右侧的Table Name和Domain Object Name将会自动填充。
* 第三步: 事先准备好对应数据库的connetor的jar包放在你的电脑任意文件夹中，然后在右侧Connector Jar字段右边的Choose按钮，选择你刚刚准备好的jar包。
* 第四步：选择你的项目所在的目录，例如D:\workspace\example-project或者/Users/youname/workspace/example-prject
* 第五步: 在Model Package输入框中输入你的数据库表对应的Java模型的model的包名，例如：`com.exmaple.model`, 右侧的Target Folder是你的model在项目中的source目录, 如果你的项目是一个maven项目的，那就是 `src/main/java`，如果是一个普通项目则一般是src。最后注意这个target folder目录一定要存在，否则代码将不会生成。
* 第六步: 在DAO package输入你的generator mapper文件生成的目录，例如 `com.example.dao`, Target Folder意思同上。
* 第七步: 最后输入你生成的XML的包名，一般我们使用项目包名, 例如 `com.example`, Target Folder意义同上，如果是maven项目一般是`src/main/resoures`。
* 第八步：最后点击Generate按钮，生成代码。如果显示Generation Completed，刚表示代码生成成功。
![generate](https://cloud.githubusercontent.com/assets/3505708/17646735/1c148d6c-6209-11e6-907d-9734d6277842.jpg)

