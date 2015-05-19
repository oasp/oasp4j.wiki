:toc:
toc::[]
:idprefix:
:idseparator: 
= OASP4J Tutorial

Tools
-----
-> Example for Windows 


Eclipse
^^^^^^ 
* Download: https://www.eclipse.org/downloads/

Maven 
^^^^^^
* Download & Info: https://maven.apache.org

  - Choose: *Run Maven*

  - In Windows JAVA_HOME needs to be stored as an environment variable 

    ** Control Panel/System and Security/System/Advanced system settings/Environment Variables

    ** System variables - select "New"

    *** Variable Name": JAVA_HOME

    *** "Variable Value": C:\Program Files\Java\jdk1.7.0_45

== Project in Eclipse

=== First overview 

. *Create a new folder structure in System C:\ -> projects\oasp*

. *Go to file://de-file10/ClientPE/OASP/oasp4j-ide/Releases/ and download*

* oasp4j-ide-software-*.zip - save and _Extrace Here_ in C:\projects\oasp 
* oasp4j-ide-scripts-*.zip - save and _Extrace Here_ in C:\projects\oasp 
* oasp4j-ide-software-1.3.1-capgemini-only.zip _Extrace Here_ in C:\projects\oasp 

** Do not use the Winodws internal ZIP folder feature to extract -> use *Extract Here* from 7zip or any other file archiver

. *Create a new file in C:\projects\oasp*

* right button click in this folder
* New -> Text Document -> save and name it _$projectLoc\variables-customized.bat_  (without .txt)

* right button click on the document -> Edit -> 
write _set SETTINGS_REL_PATH=oasp4j\oasp4j-ide\oasp4j-ide-settings\src\main\settings_ in it -> Save it

. *Check out the git repositories*


* go to root folder -> C:\projects\oasp
* click on _console.bat_
* go to workspaces folder -> cd workspaces\main
* type -> _git clone --recursive \https://github.com/oasp/oasp4js.git_
* type -> _git clone \https://github.com/oasp/oasp4js.git_
* go to C:\projects\oasp -> run _update-all-workspaces.bat_ 
** check your folder structure. It should look like this
*** conf
*** scripts
*** software
*** system
*** workspaces
**** main
*** console.bat
**** ...
**** variables-customized.bat

. *Start Eclipse from C:\projects\oasp*
* run -> _eclipse-main.bat_ to start the Eclipse IDE.
* select File -> Import -> Maven -> Existing Maven Projects -> Next 
* Root Directory: C:\projects\oasp\workspaces\main 
** you can also click the _Browse..._ button and select the folder structure
* Finish 
** if there is a exception: Auto share git projects (Waiting)
   click _Run in Background_
* go to Servers tab -> Tomcat right button click _Add and Remove..._ -> Add _oasp4j-sample-server_ -> Finish 

. *Go to C:\projects\oasp and run _console.bat_*

* check if your git client is on your path by 
** git -- help 
* go to folder structure -> cd workspaces\main\oasp4js\
** prompt: npm install -g gulp
** prompt: npm install -g bower
** prompt: npm install 

* go to folder structure -> cd java
** prompt: mvn install 

* if [INFO] BUILD SUCCESS
** go to folder structure -> cd workspaces/main/oasp4js
** prompt: gulp serve
*** if there is an Windows Security Alert -> Allow access

-> a new tab in your explorer should opened

. *Sign in*


* Test
** User Name: waiter
** Password: waiter 
*** if "Authentication failed. Please try again!" 
**** try to restart Tomcat in Eclipse
**** try to right button click on Tomcat -> Clean... or Clean Tomcat Work Directory

You should be at this page:

image::https://github.com/schowalter0112/Prints-OASP4j-Tutorial/blob/master/Git%20hub%20client/Sign%20in.jpg?raw=true[Output]
