### Oliot EPCIS Project
> Currently, you can get involved only in Multi-backend Support. 
> Since this project is open only for collaborators, please contact me via bjw0829@gmail.com or bjw0829@kaist.ac.kr if interested.

### Multi-backend Support 
### (1. MySQL, 2. Cassandra, 3. Others)
> Currently, we support MongoDB as a first backend repository due to its flexibility and scalability.
> For the back-end configurability, there is 'Configuration.json' in webapp/WEB-INF.
> You can change MongoDB to other backend (i.e. MySQL, Cassandra) <-- Please use this name
> Then, you need to write a code for Capture Interface, Query Interface.

> Firstly, in terms of Capture Interface, you can find if(Configuration.backend.equals("MongoDB")){~} in 
> CaptureService.java
> In this class, you are only permitted for appending else statements to save event or masterdata.
> Also, you are only permitted for using org.oliot.epcis.service.capture.{backend} (i.e. 
> org.oliot.epcis.service.capture.mysql or org.oliot.epcis.service.capture.cassandra) to write a storing logic.
> As you can see MongoCaptureUtil.java and org.oliot.epcis.serde.mongodb, I leverage Spring-data and its hibernate > techniques. You'd better leverage it, too. If so, use org.oliot.epcis.serde.{backend} package.

> When it comes to Query Interface, you can also find above branch logic in both RESTLikeQueryService and 
> SoapQueryService. Like Capture Interface, you are only permitted for insert in else statements to query event or > masterdata. Also, you are only permitted for using org.oliot.epcis.service.query.{backend} (i.e. 
> org.oliot.epcis.service.query.mysql or org.oliot.epcis.service.query.cassandra) to write a query logic.

### Branch Strategy
> Folk my project and Create your Branch (e.g. MySQL).
> Use permitted package and Java class.
> After finishing and testing it, your code will be merged
