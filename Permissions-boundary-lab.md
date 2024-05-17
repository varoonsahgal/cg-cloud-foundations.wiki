1. Navigate to IAM -> User Groups. Then, create a new group and give it a unique name like "Yourfullname-group".  Go ahead and attach the IAMFullAccess and AmazonEC2FullAccess policies to this group.
2. Create a NEW user and then add it to that group created in step 1 - give it a name like “yourfullname-pbtest” note down the login details of the user including the password.  Be sure to check the box giving the user access to the management console.  You can uncheck the box saying `Users must create a new password at next sign-in - Recommended`
3. Log in as that new user and see that you can access certain services because of the permissions given by the group - namely IAM and EC2
4. Log out of the new user and then back in with your normal user assigned to you.
5. Add a permission boundary to the new user by navigating to the IAM user  steps to do that:

Find your new  user on the left then:

    1. Click the arrow next to Permissions boundary (not set) to expand it.
    2. Click Set boundary.
    3. In the Filter policies field, type "ec2".
    4. Select AmazonEC2FullAccess.
    5. Click Set boundary.


6. Then login again as the new user you created
7. Try to navigate to IAM which you were able to access before - you will notice that you are no longer able to do anything in that service!
  
    2. However, you do have access to EC2. This is because the permission boundary still gives you access to that.
    3. So, the KEY takeaway here is that the permission boundary has effectively limited our access - even though we are part of a group with IAM admin access, the permission boundary has effectively taken away that access and left us with just EC2 full access.