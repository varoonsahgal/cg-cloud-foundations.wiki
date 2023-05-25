First, please delete any S3 buckets that you are not using.  We have a limit of 100 buckets for our account that we may hit.

Then, execute the tutorial available at:

https://docs.aws.amazon.com/codebuild/latest/userguide/getting-started.html

Some notes:

1. Be sure to save the files that you create before you zip them.

1. In step 4, the command to zip your files is:
 `zip -r MessageUtil.zip  buildspec.yml pom.xml src/`

1. You can make your s3 buckets public - and please make them unique by adding your name to the bucket name.

1. And for the codebuild project name, please add your name as well to make it unique from other students.

1. You might run into an error with the build - how do you fix it?  Try troubleshooting, if stuck ask your group for help or me!

1. BONUS milestone: try uploading the "input" source code to CodeCommit in AWS instead of an S3 bucket

Also, complete this lab as well:

https://docs.aws.amazon.com/codebuild/latest/userguide/sample-build-badges.html
