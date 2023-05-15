1. Inside an EC2 instance (in us-west-2 spin up a new one if you don't have one already), do EC2 connect to connect to it
1. The nice thing is that it comes with the AWS CLI - for example, you can run: `aws iam list-users`.  Go ahead and run that command.
1. It will suggest that you run `aws configure` so that you can "sign in" with your credentials to an EC2 instance.
But that’s typically a bad idea because it means that anyone in our account can then connect to that EC2 instance and retrieve the values of our credentials (access key + secret key) in our EC2 instance. That being said we will do this later in the class for convenience- although it's not something you want to do in a corporate AWS account.
1. So, what we can do instead is create a Role and assign that to our EC2 instance: go to IAM, then Roles -> create Role->


<img width="1468" alt="Screen Shot 2023-04-17 at 9 40 30 AM" src="https://user-images.githubusercontent.com/25653204/232501545-3a065615-388b-4490-b380-708abd59904e.png">

5. Recall that our goal is to give our EC2 instance the ability to list IAM users.  So, from here click on AWS Service and then under use case select EC2:

<img width="1225" alt="Screen Shot 2023-04-17 at 9 42 08 AM" src="https://user-images.githubusercontent.com/25653204/232501944-e9bb7eb0-df79-46a8-9301-4c87530df96d.png">

6. Then, click Next, and under Add permissions, search for the IAMReadOnlyAccess policy and click on that:

 
<img width="981" alt="Screen Shot 2023-04-17 at 9 44 32 AM" src="https://user-images.githubusercontent.com/25653204/232502574-2691f0bc-7408-47b6-b90d-2bb02a26a60a.png">

7. Then, click on Next.  For Role Name give it something unique - like "YourFullName-EC2Role":

<img width="1176" alt="Screen Shot 2023-04-17 at 9 46 42 AM" src="https://user-images.githubusercontent.com/25653204/232503126-738b9809-88ad-4283-93e0-b3e0571c374c.png">

8. Leave all the defaults alone and click on "Create Role".

Think - now that we have a role created what is the next step?  Well, we have to apply it to our EC2 instance.

9. To give our EC2 instance access to our role, we can go to our EC2 instance and then go to Actions and then security -> then “modify IAM role” to attach our new IAM role to the EC2 instance

<img width="1262" alt="Screen Shot 2023-02-25 at 7 39 32 PM" src="https://user-images.githubusercontent.com/25653204/232505417-6cf23831-6e70-4afa-aa22-76cf07bfc622.png">


10. Then Modify the IAM Role by selecting the role you just created in the dropdown:

<img width="1533" alt="Screen Shot 2023-04-17 at 9 58 33 AM" src="https://user-images.githubusercontent.com/25653204/232506441-b20169ad-7e4d-4536-8d18-8ffd8227344d.png">


11. Now, if you go inside the EC2 instance you should be able to SUCCESSFULLY run `aws iam list-users` to see the list of users. So, roles are how you want to provide AWS credentials to our EC2 instances and the same goes for lambdas as well.  We will see another example of this with lambdas shortly!


