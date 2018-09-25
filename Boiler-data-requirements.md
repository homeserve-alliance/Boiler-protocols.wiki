**# Device level:**
***
 Up to 15 different boiler data parameters each providing data every 5seconds recorded on the device in a tabular format on Greengrass for 4 separate streams:

1. If there is a fault code, query the data locally, run local algorithm and Lambda to invoke SMS and email. The email should go to both HomeServe shared inbox and also the customer.  An SMS alert should go to the customer. Also send 30min raw data compressed to DynamoDB for storage in case we need to query that data in the future and/or view in graphical format

2. Engineer/agent should be able to request max 7 day historical data in graphical format. The data should be sent from the device compressed and then decompressed by Lambda and populated into DynamoDB

3. Store up to 30 days of streaming data locally on device and send to AWS every 30 days compressed



 




