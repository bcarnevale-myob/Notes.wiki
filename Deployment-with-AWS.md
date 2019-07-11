## HOW TO
Run an app in an EC2 instance

### Push Code to Github
A webhook will have been set up when initialising your build with pipe. This webhook sends a POST request to Buildkite which starts to run the build

### Buildkite
---------------------------------

## I need to get my app onto and EC2 instance and then run it

- The EC2 instance needs to be able to pull the code from somewhere we can set it to have access. An S3 bucket can solve this. 
- The EC2 gets access to the S3 bucket through IAM roles. IAM roles are connected to the instance on set up. It is set with read-only permissions to the SSM parameter store. This means it cannot post any key-value pairs to the store only read them.
- The key-value pair stored is the location of the files: which S3 bucket and which files in the S3 bucket.
- Getting the files to the S3 bucket...
_________________________________

## How to deploy my app onto an EC2 instance

- Firstly, I need some source control in order for me to be able to roll back if a deployment isn't successful. GITHUB!
- I need something to build my code and run all tests to make sure it will function like it needs to before allowing it to be deployed. BUILDKITE!
- I need something to let Buildkite know when a change has been pushed to Github. WEBHOOKS!
- I need something that will run my code in buildkite just as if it was running when deployed in an EC2 instance. AGENTS!
- I need something to make sure that no matter who or where my code is running, the environment is always set up the same. DOCKER!
- I need something that will allow my EC2 instance to pull my code. S3 BUCKET!
- I need a way for my EC2 instance to know where to find my files. SSM PARAMETER STORE!
- I need a way for my EC2 instance to have access to reading my key-pair values in SSM. IAM ROLES!
- I need my EC2 instance to know what to do with the files once it has pulled them. USER-DATA!
- What about when I want to deploy a change. I need my EC2 instance to replace the old source code with the new code. AUTO-SCALING GROUPS (ASG)!