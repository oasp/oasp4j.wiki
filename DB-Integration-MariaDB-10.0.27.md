:toc: macro
toc::[]

# Guide for DBIntegration of MariaDB 10.0.27

OASP4J is by default configured with the H2 Databse. 
 
To integrate OASP4J with the MariaDB 10.0.27, as a first step, MariaDB 10.0.27 Database has to be installed .  Follow the link [here](https://mariadb.com/kb/en/mariadb/installing-mariadb-msi-packages-on-windows/) to install MariaDB 10.0.27

## DB Integration – Enabling MariaDB 10.0.27 and disabling h2 Database

•	Assuming the MariaDB database that is created is *restaurant*, execute the following script to create Flyway MetaData Table *schema_version* in the database *restaurant*

[source,java]
--------
USE [restaurant]
GO

/****** Object:  Table [dbo].[schema_version]    Script Date: 12/02/2016 15:48:34 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[schema_version](
	[version_rank] [int] NOT NULL,
	[installed_rank] [int] NOT NULL,
	[version] [nvarchar](50) NOT NULL,
	[description] [nvarchar](200) NULL,
	[type] [nvarchar](20) NOT NULL,
	[script] [nvarchar](1000) NOT NULL,
	[checksum] [int] NULL,
	[installed_by] [nvarchar](100) NOT NULL,
	[installed_on] [datetime] NOT NULL,
	[execution_time] [int] NOT NULL,
	[success] [bit] NOT NULL,
 CONSTRAINT [schema_version_pk] PRIMARY KEY CLUSTERED 
(
	[version] ASC
)WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY]
) ON [PRIMARY]

GO

ALTER TABLE [dbo].[schema_version] ADD  DEFAULT (getdate()) FOR [installed_on]
GO
--------
 
•	Uncomment the dependency for MariaDB 10.0.27 Java Connector in oasp4j-sample-core/_pom.xml_. Dependency for MariaDB 10.0.27 is as follows : 

[source,java]
--------
<dependency>
   <groupId>org.mariadb.jdbc</groupId>
   <artifactId>mariadb-java-client</artifactId>
   <version>1.5.4</version>
</dependency>
--------
•	Change the value of following property ‘spring.datasource.url’ in following file ‘oasp4j-sample-core/src/main/resources/config/application-mysql.properties’. Accordingly, change the following properties

	* Hostname
	* Port
	* Database Name
	* spring.datasource.username
	* spring.datasource.password

•	Comment the spring active profile *h2mem* and uncomment the spring active profile *mysql* in oasp4j-sample-core/src/main/resources/config/_application.properties_

•	Comment the line that has spring active profile *junit* and uncomment the line that has spring active profiles *junit* and *mysql* separated by comma in the file oasp4j-sample-core/src/test/resources/config/_application.properties_

•	Rename the following SQL files as given below

TBD

*Note*: Make sure that JUNIT Test cases run successfully for OASP4J Project using the command *‘mvn clean install’*.

Assuming that OASP4J is integrated with MariaDB 10.0.27, following are the steps to enable H2 Database

## DB Integration – Disabling MariaDB and enabling H2 Database

•	Comment the dependency for MariaDB 10.0.27 Java Connector in oasp4j-sample-core/pom.xml. Dependency for MariaDB 10.0.27  is as follows 

[source,java]
--------
<!--
<dependency>
<groupId>org.mariadb.jdbc</groupId>
      	<artifactId>mariadb-java-client</artifactId>
      	<version>1.5.4</version>
</dependency>
-->
--------

•	Comment the spring active profile *mysql* and uncomment the spring active profile *h2mem* in oasp4j-sample-core/src/main/resources/config/_application.properties_

•	Uncomment the line that has spring active profile *junit* and comment the line that has spring active profiles *junit* and *mysql* separated by comma in the file oasp4j-sample-core/src/test/resources/config/_application.properties_.

•	Rename the following  SQL files as given below

TBD

*Note*: Make sure that JUNIT Test cases run successfully for OASP4J Project using the command *‘mvn clean install’*.

## Run the sample application with the Angular JS Client: 

•	Follow the steps mentioned [here](https://github.com/oasp/oasp4js/wiki/tutorial-jspacking-angular-client)

## Run the sample application with the Sencha Client: 

•	Follow the steps mentioned [here](https://github.com/devonfw/devon/wiki/getting-started-deployment-on-tomcat)