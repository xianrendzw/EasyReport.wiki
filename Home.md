A simple and easy to use Web Report System for java

EasyReport是一个简单易用的Web报表工具,它的主要功能是把SQL语句查询出的行列结构转换成HTML表格(Table)，
并支持表格的跨行(RowSpan)与跨行(ColSpan)。同时它还支持报表Excel导出、图表显示及固定表头与左边列的功能。

## 1.开发环境(Development Environment)
	[jdk1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
	[maven3](http://maven.apache.org/download.cgi)

## 2.安装与部署(Installation & Deployment)
### 2.1 从源代码安装(From Source Code)
	首先确定安装好jdk1.8与maven3，并配置好maven仓库，然后按如下步骤操作：
	<pre>
		step1:git clone https://github.com/xianrendzw/EasyReport.git
		step2:cd yourgitrepository/EasyReport
		step3:修改 EasyReport/easyreport-web/src/main/filters/${env}.properties 数据库连接的用户名与密码
		step4:mv -DskipTests package
		step5:mvn spring-boot:run -pl easyreport-web 运行
                step5:通过localhost:8080访问
	</pre>
