**# Device level:**
***
 Up to 15 different boiler data parameters each providing data every 5seconds recorded on the device in a tabular format on Greengrass for 4 separate streams:

* Store up to last 24hrs of streaming data
* Take the average readings of all the boiler data parameters after 24hrs before overwriting and store on the device for 29 days. Send the monthly average of each data point on the 30th day. 
* If there is a fault code, query the data using a Lambda function and only select data which is relevant to that fault code and sent via MQTT to cloud. 
* Have tabular space for if an agent/engineer places a data log request. The log will run for max 7 days and is stored on the device until requested

**# Cloud level:**
***
 Data being sent to the cloud should be minimal and only when:

* When there is a fault (after the rules engine on the device has confirmed) an alert should be sent via SNS both text and email. The platform should also update the customers account to say there is an error (Full UI/UX specification will be provided by HomeServe).
* Agent/engineer should be able to (only when needed) request up to the last 24hr data for 3 parameters on the device using a Lambda function and view it in graphical and tabular format
* Agent/engineer should be able to place a data log for a maximum of 7 days for 3 parameters. Data is stored on the device and then at the end of the 7 day they can request the file. 
* Average data values every month for the 15 boiler data parameters compressed should be stored in the cloud for reporting procedures or tracking changes in value over months. 

 




