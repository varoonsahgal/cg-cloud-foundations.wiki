Execute the tutorial at: https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-simple-codecommit.html

Please ensure you are in the `us-west-2` region as you go through the lab.  You can validate that in the top right corner of the AWS console.

Please skip steps 1 and 2 - instead of creating a repository in CodeCommit - you should go ahead and create a repo in Github instead.  If you are creating a brand new Github account, you will also need to setup a personal access token so that you can push from the command line to your Github repository.

Please create a new public Github account if you do not already have one by going to github.com

<!--
Instructions on setting up a personal access token for Github: https://docs.github.com/en/enterprise-server@3.9/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
 -->

You should create a repository with the same contents as this repo here: https://github.com/varoonsahgal/sample-aws-ap

To do so, go here inside a VM, using your personal Github account: https://github.com/new/import


Then, go ahead and run through steps 3-7.  Please be sure to give everything unique names (IAM roles, EC2 instances, etc).  Some very important additional notes are here - please read carefully:

In Step 3, part 7 when creating the EC2 instance, give the security group a unique name by clicking on edit in the network settings in the create EC2 page.

In `Step 5: Create your first pipeline in CodePipeline`, part 6 - instead of choosing codecommit as the source provider, choose github via OAuth app:

- Make sure that you are logged into Github
- Then click on the button that says "Connect to Github"

<img width="807" alt="Screen Shot 2023-10-23 at 11 24 44 PM" src="https://github.com/varoonsahgal/cg-edge-2023/assets/25653204/c6eaaf6a-0ee9-428f-97fe-8c53713c1296">

- And then click on the `Install a new app` button as well:


<img width="595" alt="Screen Shot 2023-10-24 at 2 18 34 PM" src="https://github.com/varoonsahgal/cg-edge-2023/assets/25653204/0bcc605a-a951-441f-9654-469058916139">


Then, click on your github account - and select the repository that you want to connect.  
This is how AWS communicates with Github!:

<img width="582" alt="Screen Shot 2023-10-24 at 2 19 06 PM" src="https://github.com/varoonsahgal/cg-edge-2023/assets/25653204/4d41d917-559d-441c-b6b6-d6ed0d6d48c1">

- AWS should auto-detect and connect to your github account
- You should then see a list of repositories under `Repository name`
- For the branch name, select `main` - that should be the default branch of your new github repository

- In Step 6 -  `Step 6: Modify code in your CodeCommit repository`, just do part 3 by directly copying the file into your github repository.



Bonus milestone: if you finish early try to modify the repository to build a Docker application.  You can modify the application any way you like.  Create a Dockerfile and add a CodeBuild step to CodePipeline as well.


