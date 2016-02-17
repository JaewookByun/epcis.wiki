### Environment
* Java 1.7 - [JAVA SE](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Tomcat 8 - [Tomcat](http://tomcat.apache.org/)
* Springframework 4 - [Springframework](http://projects.spring.io/spring-framework/)
* MongoDB 3.0.4 - [MongoDB](http://www.mongodb.org/)

### Setting up Maven Project
1. Install Tomcat, MongoDB
2. Install Eclipse
3. Get the project
   > git clone "https://github.com/JaewookByun/epcis.git"

   > git clone "https://github.com/JaewookByun/gcp"     ( new dependency since v1.1.4 )
4. Import Maven Project
   Project Explorer - right click - import - 
   - Existing Maven Projects - Next
   - Find Root directory of my maven project with Browse... - finish
5. Install Maven Project
   In the project explorer - epcis - right click - Maven - Update Projects
   In the project explorer - epcis - right click - Run as - Maven Clean
   In the project explorer - epcis - right click - Run as - Maven Install

### Running EPCIS
1. Run MongoDB
   - For distributed setting, please see 'Basic Distributed Setting'
2. Run EPCIS on tomcat

### Tutorial
There are two methods to use EPCIS ( SOAP based , REST based )
Once installing and starting epcis server, see main page (i.e. index.html)
This page introduces epcis services regarding two web services