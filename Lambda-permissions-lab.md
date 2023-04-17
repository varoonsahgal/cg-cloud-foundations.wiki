2. Navigate to AWS Lambda.
3. Click Create function.
4. Ensure that Author from scratch is selected.
5. In the Basic information section, set the following values:
    * Function name: “<YourFullNameHere>CreateDynamoDBTable"
    * Runtime: Python 3.7
6. In Permissions, create a new role with basic Lambda permissions.
7. Create the Lambda function.
8. Copy and paste the Lambda function code from GitHub.
9. Deploy the Lambda function.


1. Click Test.
2. Create an empty test event.  In other words, leave the JSON test event just an empty set of curly braces - “{ }”
3. Name the test event.
4. Click Create.
5. Click Deploy.
6. Click Test.
7. Observe the "not authorized" error message.



1. Open the CreateDynamoDBTable Lambda function.
2. Click the Configuration tab.
3. Click the Permissions tab.
4. Click the execution role name.

<img width="1321" alt="Screen Shot 2023-04-17 at 8 20 30 AM" src="https://user-images.githubusercontent.com/25653204/232485922-d1f38525-a527-44d1-839b-aa0273bfdc2c.png">


21. Then, click on Add Permissions->Attach Policies:

<img width="1072" alt="VaroonCreateDynamoDBTable-role-06knoegy" src="https://user-images.githubusercontent.com/25653204/232485950-e99f9eeb-c890-4bd7-a962-2c3fc8774cbc.png">


22. Search for dynamodb, and then select the AmazonDBFullAccess Policy -> then click on “Add Permissions”:

<img width="1330" alt="Screen Shot 2023-04-17 at 8 28 29 AM" src="https://user-images.githubusercontent.com/25653204/232486001-74394989-3b92-4b3e-b655-d4515a69b2a9.png">

￼
23. Navigate back to your AWS Lambda and test the function again.
24. Observe that the table was created successfully in Dynamodb this time around.  This is because the lambda now has the right permissions