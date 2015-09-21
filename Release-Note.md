### Version 1.1.3 ###
- Servlet 3.1 updated with Tomcat 8 container
- Asynchronous capture supported
- MongoDB Backend Updated ( Now, we support 3.x version )
- Thanks to [Sungpil Woo](https://github.com/woosungpil)

### Version 1.1.2 ###
- Subscribe Method Enhanced with 'ignoreReceivedEvent' field. 
- It plays with 'initialRecordTime' field. 
- If 'ignoreReceivedEvent' field is true, scheduler updates 'initialRecordTime' to each scheduled time.
- Then, a client can always receive events which only never seen. 

### Version 1.1.1 ###
- Thanks to [Sungpil Woo](https://github.com/woosungpil)
- Lightweight Capture Interface with JSON-formatted events
- All events can be verified with JSON-schema compatible with standard EPCIS events developed by us