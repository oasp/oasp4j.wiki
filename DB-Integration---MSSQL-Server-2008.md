**OASP4J - Guide for DBIntegration of MS SQL Server 2008**


Note : One can ignore the following section if they are well versed with installation process of the MS SQL Server 2008. 
MSSQL Server 2008 Installation and Configuration 
•	In ‘Server Configuration’ step, specify the “Service Accounts” as shown in the screenshot. Click NEXT Button.
 
•	In ‘Database Engine Configuration’ step, specify the “Authentication Mode” as shown in the screenshot. Click NEXT Button.
 
•	In ‘Analysis Services Configuration’ step, specify the “Account Provisioning” as shown in the screenshot. Click NEXT Button.
 
•	In ‘Reporting Services Configuration’ step, specify the “reporting service configuration mode” as shown in the screenshot. Click NEXT Button.
 
•	In ‘Error and Usage Reporting’ step, check if you want to automatically send information to the server, as shown in screenshot. Click NEXT Button.
 
•	Alternatively, you can select the default configuration for above steps and complete the installation.  
DB Integration – Enabling MSSQL Server 2008 and disabling H2 Database
•	Assuming the MS SQL database that is created is restaurant , execute the script attached to create Flyway MetaData Table schema_version in the database restaurant
 
•	Uncomment column annotation for ‘user’ attribute in oasp4j-jpa-envers/src/main/java/io/oasp/module/jpa/dataaccess/api/AdvancedRevisionEntity.java. Below is the uncommented code for reference
/** @see #getUser() */
/** UnComment the following line completely (Column Annotation) in case of database other than MS SQL Server 2008 */
@Column(name = "[user]") 
private String user;
•	Uncomment the dependency for MSSQLServer 2008 jdbc driver in oasp4j-sample-core/pom.xml. Uncomment dependency below:
<dependency>
        		<groupId>com.microsoft.sqlserver</groupId>
        		<artifactId>sqljdbc</artifactId>
        		<version>4.0</version>
      	</dependency>

•	Uncomment the query to retrieve id’s from Bill table for payed=1 in oasp4j-sample-core/src/main/resources/META-INF/orm.xml and comment the one for H2 Database. Uncomment code below:
     	<named-native-query name="get.all.ids.of.payed.bills">
<query><![CDATA[SELECT id FROM Bill WHERE payed = 1]]></query>
     	</named-native-query>
	
•	Change the value of following property ‘spring.datasource.url’ in following file ‘oasp4j-sample-core/src/main/resources/config/application-mssql.properties’. Accordingly, change the following properties:
•	Hostname
•	Port
•	Database Name
•	spring.datasource.username
•	spring.datasource.password
•	Rename the following  SQL files as given below 
Existing Name	New Name
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0001__R001_Create_schema_MSSQL.sql.mssql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0001__R001_Create_schema_MSSQL.sql
oasp4j-sample-core/src/main/resources/db/migration/h2/ V0001__R001_Create_schema.sql	oasp4j-sample-core/src/main/resources/db/migration/h2/ V0001__R001_Create_schema.sql.h2
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0002__R001_Master_data_MSSQL.sql.mssql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0002__R001_Master_data_MSSQL.sql
oasp4j-sample-core/src/main/resources/db/migration/ V0002__R001_Master_data.sql	oasp4j-sample-core/src/main/resources/db/migration/ V0002__R001_Master_data.sql.h2
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0003__R001_Add_blob_table_and_data_MSSQL.sql.mssql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0003__R001_Add_blob_table_and_data_MSSQL.sql
oasp4j-sample-core/src/main/resources/db/migration/ V0003__R001_Add_blob_table_and_data.sql	oasp4j-sample-core/src/main/resources/db/migration/ V0003__R001_Add_blob_table_and_data.sql.h2
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0004__R001_Add_batch_tables_MSSQL.sql.mssql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0004__R001_Add_batch_tables_MSSQL.sql
oasp4j-sample-core/src/main/resources/db/migration/ V0004__R001_Add_batch_tables.sql	oasp4j-sample-core/src/main/resources/db/migration/ V0004__R001_Add_batch_tables.sql.h2
oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data.sql	oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data.sql.h2
oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data_MSSQL.sql.mssql	oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data_MSSQL.sql
oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data.sql	oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data.sql.h2
oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data_MSSQL.sql.mssql	oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data_MSSQL.sql
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema.sql	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema.sql.h2
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema_MSSQL.sql.mssql	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema_MSSQL.sql
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data.sql  	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data.sql.h2  
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data_MSSQL.sql.mssql	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data_MSSQL.sql

•	Comment the spring active profile h2mem and uncomment the spring active profile mssql in oasp4j-sample-core/src/main/resources/config/application.properties

Note: Make sure that JUNIT Test cases run successfully for OASP4J Project using the command ‘mvn clean install’.
Assuming that OASP4J is integrated with MS SQL Server 2008, following are the steps to enable H2 Database.

DB Integration – Disabling MSSQL Server 2008 and enabling H2 Database
•	Comment column annotation for ‘user’ attribute in oasp4j-jpa-envers/src/main/java/io/oasp/module/jpa/dataaccess/api/AdvancedRevisionEntity.java. Below is the commented code for reference
/** @see #getUser() */
/** Comment the following line completely (Column Annotation) in case of database other than MS SQL Server 2008 */
/* @Column(name = "[user]") */
private String user;
•	Comment the dependency for MSSQLServer 2008 jdbc driver in oasp4j-sample-core/pom.xml. 

<!--
      	<dependency>
        		<groupId>com.microsoft.sqlserver</groupId>
        		<artifactId>sqljdbc</artifactId>
        		<version>4.0</version>
      	</dependency>
-->
•	Uncomment the query to retrieve id’s from Bill table for payed=true in oasp4j-sample-core/src/main/resources/META-INF/orm.xml and comment the one that exists for MS SQL Server. 
<named-native-query name="get.all.ids.of.payed.bills">
<query><![CDATA[SELECT id FROM Bill WHERE payed = true]]></query>
     	</named-native-query>

•	Rename the following SQL files as given below 
Existing Name	New Name
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0001__R001_Create_schema_MSSQL.sql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0001__R001_Create_schema_MSSQL.sql.mssql
oasp4j-sample-core/src/main/resources/db/migration/h2/ V0001__R001_Create_schema.sql.h2	oasp4j-sample-core/src/main/resources/db/migration/h2/ V0001__R001_Create_schema.sql
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0002__R001_Master_data_MSSQL.sql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0002__R001_Master_data_MSSQL.sql.mssql
oasp4j-sample-core/src/main/resources/db/migration/ V0002__R001_Master_data.sql.h2	oasp4j-sample-core/src/main/resources/db/migration/ V0002__R001_Master_data.sql
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0003__R001_Add_blob_table_and_data_MSSQL.sql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0003__R001_Add_blob_table_and_data_MSSQL.sql.mssql
oasp4j-sample-core/src/main/resources/db/migration/ V0003__R001_Add_blob_table_and_data.sql.h2	oasp4j-sample-core/src/main/resources/db/migration/ V0003__R001_Add_blob_table_and_data.sql
oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0004__R001_Add_batch_tables_MSSQL.sql	oasp4j-sample-core/src/main/resources/db/migration/mssql/ V0004__R001_Add_batch_tables_MSSQL.sql.mssql
oasp4j-sample-core/src/main/resources/db/migration/ V0004__R001_Add_batch_tables.sql.h2	oasp4j-sample-core/src/main/resources/db/migration/ V0004__R001_Add_batch_tables.sql
oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data.sql.h2	oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data.sql
oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data_MSSQL.sql	oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data_MSSQL.sql.mssql
oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data_MSSQL.sql	oasp4j-sample-core/src/ test/resources/AllTests/setup/db/ V9001_1__Delete_data_MSSQL.sql.mssql

oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data.sql.h2	oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data.sql
oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data_MSSQL.sql	oasp4j-sample-core/src/ test/resources/ BillExportJobTest/setup/db/ V9901_1__Import_data_MSSQL.sql.mssql
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema.sql.h2	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema.sql
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema_MSSQL.sql	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0001__R001_Create_schema_MSSQL.sql.mssql
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data.sql.h2  	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data.sql  
oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data_MSSQL.sql	oasp4j-sample-core/src/ test/resources/db/tablemanagement/ V0002__R001_Master_data_MSSQL.sql.mssql

•	Uncomment the spring active profile h2mem and comment the spring active profile mssql in oasp4j-sample-core/src/main/resources/config/application.properties

•	Uncomment the line that has spring active profile junit and comment the line has spring active profiles junit and mssql separated by comma in the file oasp4j-sample-core/src/test/resources/config/application.properties 

Note: Make sure that JUNIT Test cases run successfully for OASP4J Project using the command ‘mvn clean install’.
Run the sample application with the Angular JS Client 
•	Follow the steps mentioned here 

Run the sample application with the Sencha Client
 
•	Follow the steps mentioned here 

