# Guide for DBIntegration of MariaDB 10.0.27

OASP4J is by default configured with the H2 Databse. 
 
To integrate OASP4J with the MariaDB 10.0.27, as a first step, MariaDB 10.0.27 Database has to be installed .  Follow the link [here](https://mariadb.com/kb/en/mariadb/installing-mariadb-msi-packages-on-windows/)to install MariaDB 10.0.27

## DB Integration – Enabling MariaDB 10.0.27 and disabling h2 Database

•	Assuming the MariaDB database that is created is restaurant, execute the script attached to create Flyway MetaData Table schema_version in the database restaurant

•	Assuming the MariaDB database that is created is restaurant, execute the script attached to create Flyway MetaData Table schema_version in the database restaurant
 
•	Uncomment the dependency for MariaDB 10.0.27 Java Connector in oasp4j-sample-core/pom.xml. Dependency for MariaDB 10.0.27 is as follows : 

    		<dependency>
      			<groupId>org.mariadb.jdbc</groupId>
      			<artifactId>mariadb-java-client</artifactId>
      			<version>1.5.4</version>
    		</dependency>

•	Change the value of following property ‘spring.datasource.url’ in following file ‘oasp4j-sample-core/src/main/resources/config/application-mysql.properties’. Accordingly, change the following properties:
	* Hostname
	* Port
	* Database Name
	* spring.datasource.username
	* spring.datasource.password

•	Comment the spring active profile h2mem and uncomment the spring active profile mysql in oasp4j-sample-core/src/main/resources/config/application.properties

•	Comment the line that has spring active profile junit and uncomment the line that has spring active profiles junit and mysql separated by comma in the file oasp4j-sample-core/src/test/resources/config/application.properties

•	Rename the following SQL files as given below

TBD

Note: Make sure that JUNIT Test cases run successfully for OASP4J Project using the command ‘mvn clean install’.

Assuming that OASP4J is integrated with MariaDB 10.0.27, following are the steps to enable H2 Database

DB Integration – Disabling MariaDB and enabling H2 Database
•	Comment the dependency for MariaDB 10.0.27 Java Connector in oasp4j-sample-core/pom.xml. Dependency for MariaDB 10.0.27  is as follows : 

<!--
<dependency>
<groupId>org.mariadb.jdbc</groupId>
      	<artifactId>mariadb-java-client</artifactId>
      	<version>1.5.4</version>
</dependency>
-->
•	Comment the spring active profile  mysql and uncomment the spring active profile h2mem in oasp4j-sample-core/src/main/resources/config/application.properties

•	Uncomment the line that has spring active profile junit and comment the line that has spring active profiles junit and mysql separated by comma in the file oasp4j-sample-core/src/test/resources/config/application.properties.

•	Rename the following  SQL files as given below

TBD

Note: Make sure that JUNIT Test cases run successfully for OASP4J Project using the command ‘mvn clean install’.

Run the sample application with the Angular JS Client: 

•	Follow the steps mentioned here 

Run the sample application with the Sencha Client: 

•	Follow the steps mentioned here  

