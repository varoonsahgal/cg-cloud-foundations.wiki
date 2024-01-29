Please be sure that you are in the `us-west-2` region for all resources that you will create in this lab.

Then, execute the lab here:

https://aws.amazon.com/getting-started/hands-on/build-serverless-web-app-lambda-apigateway-s3-dynamodb-cognito/

Some notes:


1a. In module 1, use your own IAM user to deal with CodeCommit - you can generate
CodeCommit credentials using your IAM user

Also, for the repository that you create in CodeCommit - make sure that the name is unique.

1b. When you get to module 4 -> Create a new resource and method -> step Q:

You will not see the Cognito user pool authorizer in the drop-down list so you will need to add it manually - to do that: 

a. You will need to add an authorizer on the left in API gateway - and for the parameters you can do this:

Tokensource: Authorization
Tokenvalidation - empty

b. Getting the token can be difficult for testing so you can skip that for now

c. use your own IAM user to deal with CodeCommit - generate
CodeCommit credentials using your IAM user)


2. Please be sure to give unique names for all resources you create - this is because we are using a shared account, so we can not have 2 or more resources (like lambdas) with the same exact name - and the same goes for other AWS services.  You can do that by adding your name and/or initials to the different resources.  Please be sure to note down the names that you use and be consistent as well.

3.  If you run into issues ask your breakout room for help.  Please be open to troubleshooting and fixing issues - that's when you really start learning!

4.  Again, please be sure to do everything in the `us-west-2` region.

5. Note that in order to get the map working in the last step you may have to make these modifications:

Inside the ride.html  file 
if you are using js.arcgis.com in your html - change the version from 4.3 to 4.6 and redeploy
<script src="https://js.arcgis.com/4.6/"></script>