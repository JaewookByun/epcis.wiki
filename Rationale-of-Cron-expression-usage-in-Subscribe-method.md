### EPCIS Query Schedule ###
> In section 8.2.5.3 in [EPCIS v1.1 specification](http://www.gs1.org/docs/epc/epcis_1_1-standard-20140520.pdf), there is a description how to define a schedule.
> It contains a normative format for the schedule and details on elements in the format to facilitate its common usage in syntax level.
> However, in semantic level, there are only some examples, thus yielding each EPCIS implementation to work differently.
> Therefore, Oliot EPCIS adopts the syntax and semantic of [Cron Expression](http://www.quartz-scheduler.org/documentation/quartz-1.x/tutorials/crontrigger) in a circumstance where cron is a UNIX tool that has been around for a long time, so its scheduling capabilities are powerful and proven. 

### EPCIS Query Interface with SOAP ###
> Elements in the standard schedule format can be directly mapped to Elements in Cron Expression, and just the semantic follows Cron expression's one. 

### Oliot EPCIS Query Interface with REST ###
> This API directly receives Cron expression. For detail information, refer to the online manual in [Base Oliot URL]/epcis/rest-like_service.html or [Temporal Server](http://143.248.56.100:8080/epcis/rest-like_service.html)