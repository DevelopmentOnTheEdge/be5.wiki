https://www.mkyong.com/maven/how-to-deploy-maven-based-war-file-to-tomcat/    
### 1.1 Tomcat Authentication    
%TOMCAT7_PATH%/conf/tomcat-users.xml    
```xml
<?xml version='1.0' encoding='utf-8'?>
<tomcat-users>

	<role rolename="manager-gui"/>
	<role rolename="manager-script"/>
	<user username="admin" password="password" roles="manager-gui,manager-script" />

</tomcat-users>
```
### 1.2 Maven Authentication    
%MAVEN_PATH%/conf/settings.xml    
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings ...>
	<servers>

		<server>
			<id>TomcatServer</id>
			<username>admin</username>
			<password>password</password>
		</server>

	</servers>
</settings>
```