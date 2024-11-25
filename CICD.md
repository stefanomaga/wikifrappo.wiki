# JENKINS

## Pipeline

### Label

Go to Manage Jenkins->Manage Nodes. 
You can chose one of these nodes as your agent. 
Take the string from the column "name". 
If the name of one of your nodes is for example "master" you can write:

    pipeline {
        agent {
            label 'master'
        }
        ...
    }

[Jenkins doesn't have label Linux](https://stackoverflow.com/questions/52644447/jenkins-doesnt-have-label-linux)

## Bitbucket

### Bitbucket Project

[How to Create a Bitbucket Project in Jenkins](https://www.youtube.com/watch?v=85b6fiVolfk)

### Bitbucket Branch Source

**Notes**
* Unlike GitHub, in Bitbucket, **team admins do not have access to forks**. 
This means that when you have a private repository, or a private fork of a public repository, the team admin will not be able to see the PRs within the fork.

[Bitbucket Branch Source](https://plugins.jenkins.io/cloudbees-bitbucket-branch-source/)

### Deprecated: Bitbucket Branch Source

> As far as I know, the Bitbucket Team/Project job type was provided by the **Bitbucket Branch Source plugin**.

> With the introduction of the **Bitbucket Server Integration plugin**, I think this job type has been deprecated and removed.

> The Bitbucket Server Integration plugin focuses on providing a more streamlined and reliable experience for integrating Jenkins with Bitbucket.
> I’m not so sure it supports the Bitbucket Team/Project job type, and instead, it encourages the use of Multibranch Pipelines and/or Bitbucket Branch Source in Jenkins jobs.

> So, if I understood correctly, if you want to use the Bitbucket Team/Project job type, you would need to uninstall the Bitbucket Server Integration plugin and install the Bitbucket Branch Source plugin instead (I haven’t tried that).

> I can’t find any document recommending that but isn’t the recommended approach to use Multibranch Pipelines with Bitbucket as the branch source nowadays?
> I think this provides similar functionality to the Bitbucket Team/Project job type, including automatic job creation for Bitbucket repositories and branches.

[Unable to view Bitbucket team/Project item type in jenkins after installing bitbucket server integration plugin](https://community.jenkins.io/t/unable-to-view-bitbucket-team-project-item-type-in-jenkins-after-installing-bitbucket-server-integration-plugin/14882)

### Bitbucket Server Integration

**Install the plugin**
To install the plugin:

1. In Jenkins, go to **Jenkins** > **Manage Jenkins** > **Manage Plugins**.
2. Select the **Available** tab.
3. Search for BitBucket Server Integration.
4. Tick the checkbox.
5. Select **Install without Restart**.

> The status will change to **Success** when the plugin is installed.

[Bitbucket Server Integration](https://plugins.jenkins.io/atlassian-bitbucket-server-integration/)

### Bitbucket Filter Project Trait

**Features**
This plugin adds two new filters to jobs with type Bitbucket Team/Project:

* Filter by Bitbucket project key using a regular expression
* Filter by Bitbucket project name using a regular expression

> With the use of the filters you can scan your whole organisation on Bitbucket Cloud, but only create jobs for repositories that match a particular project.

[Bitbucket Filter Project Trait](https://plugins.jenkins.io/bitbucket-filter-project-trait/)

### Jenkins Setup
> Firstly, we need to install the necessary Jenkins plugins.

> Git Parameter - **https://plugins.jenkins.io/git-parameter/** - adds git parameters to the Jenkins pipelines, you can use it to specify the branch to check in or any other things used in the Jenkins pipeline.

> Build Authorization Token Root Plugin - **https://plugins.jenkins.io/build-token-root/** - allows to use the build token for external builds.

> Secondly, create a Jenkins Pipeline that checks out and builds the code.

Afterwards, add branch as a parameter.

1. Generate an authentication token and make sure you don’t share it.
2. Add create your super simple pipeline that builds the branch or just print the hello world message.
3. Now we are ready for the Bitbucket Server configuration.

[How to integrate Bitbucket Server with Jenkins Pipelines](https://www.moveworkforward.com/blog/how-to-integrate-bitbucket-server-with-jenkins-pipelines)

## NodeJS

### Plugin

**Adding Node.js to Jenkins**
> Now that GitHub is completely configured we also need to set up the Node.js installation for Jenkins. 
> To do this go to `Manage Jenkins -> Global Tool Configuration` and scroll a bit down to the NodeJS section. 
> The NodeJS plugin that we installed earlier allows you to install and manage different versions of Node.js and use those different versions when you're building apps. 
> You can add a new Node.js installation and if you keep the box `install from nodejs.org` selected you can choose the version that you want to work with.
> As soon as you hit Save it will install your new version.

[Continuous Integration and Deployment with Jenkins and Node.js](https://community.tibco.com/articles/37_tibco-platform/40_integration/continuous-integration-and-deployment-jenkins-and-nodejs/#Adding_Nodejs_Jenkins)

### Yarn

You can set `yarn` as a installable dependency in the node tool configuration.

> After defining the **NodeJS** tool, you can declare which global packages you want to install.

> You will find it in the Global Tool Configuration menu in the Manage Jenkins section.

> Each time your pipeline's is builded, the tool will provide a **NodeJS** environment with yarn installed.

[How to enable Yarn for Jenkinsfile Pipeline syntax?](https://stackoverflow.com/questions/51531027/how-to-enable-yarn-for-jenkinsfile-pipeline-syntax)

## AWS

### Manual

**Upload To AWS S3**
> We reference to document of Pipeline: AWS Steps(**https://github.com/jenkinsci/pipeline-aws-plugin**). 
> We can see that the primary function are explained, while some arguments in method are not. 
> So, Here is my practice and experience.

In Job Step:

1. `withAWS`:equals to login. The arguments below are used to login.

    a. `region`: The AWS region

    b. `credentials`: the credential we create early.

2. `s3Upload`: uplaod file/ folder to AWS S3.

    a. `file`: The file/folder name(in Jenkins workspace) you want to upload

    b. `bucket`:The bucket name in AWS S3 you want to upload to

    c. `path`: The path folder in the bucket you want to upload to(if not exist, a new folder will be created)

In Post Job Step( means the job in step is done, no matter success or fail):

1. if success: send the notification through **Teams WebHook**, contains commit id, s3 resource url.
2. if fail: send the notification through **Teams WebHook**,

The web-hook plugin `office365ConnectorSend` also provide some argument to use. 
Here are what i’m used:

1. `message`: The main message(content), which is compatible with html tag.
2. `status`: The Status String
3. `webhookUrl`: use teams to setup a Webhook for Jenkins, and you’ll get one url, copy and paste it here.

    stage("Upload"){
            steps{
                    withAWS(region:"${region}", credentials:"${aws_credential}){
                        s3Upload(file:"${TAG_NAME}", bucket:"${bucket}", path:"${TAG_NAME}/")
                    }    
            }
            post {
                    success{
                        office365ConnectorSend message: "${notify_text}<br>commit id: ${commitId}", status:"Success Upload", webhookUrl:"${webHook_url}"
                    }
                    failure{
                        office365ConnectorSend message: "Fail build,<br> see (<${env.BUILD_URL}>)", status:"Fail Upload", webhookUrl:"${webHook_url}"
                    }
            }
    }

[Build a Jenkins Pipeline to Upload Files to AWS S3](https://noahhsu.medium.com/jenkins-pipeline-practice-using-git-maven-docker-aws-s3-teams-4120dd64cbc4)

### Example

**Detailed steps:**

1. Install Pipeline AWS Plugin. Go to Manage Jenkins -> Manage Plugins -> Available tab -> Filter by 'Pipeline AWS'. Install the plugin.
2. Add Credentials as per your environment. Example here: Jenkins > Credentials > System > Global credentials (unrestricted) -> Add Kind = AWS Credentials and add your AWS credentials Note the ID
3. Then in your Pipeline project (Similar to the code I use)

        stage('Upload') {

            dir('path/to/your/project/workspace'){

                pwd(); //Log current directory

                withAWS(region:'yourS3Region',credentials:'yourIDfromStep2') {

                     def identity=awsIdentity();//Log AWS credentials

                    // Upload files from working directory 'dist' in your project workspace
                    s3Upload(bucket:"yourBucketName", workingDir:'dist', includePathPattern:'**/*');
                }

            };
        }

[Jenkins pipeline: how to upload artifacts with s3 plugin](https://stackoverflow.com/questions/42074736/jenkins-pipeline-how-to-upload-artifacts-with-s3-plugin)

### Summary

> In this project, we will upload a file to AWS s3 using Jenkins. For this project, you should have your AWS user access key ready for programmatic access.

So Now Let's start

1. Navigate to your Jenkins - x.x.x.x:8080 URL and Click "Manage Jenkins"
2. First You have to install a plugin - `Pipeline: AWS Steps`. for this Click on manage plugin then available plugin search and install it.
3. As you can see mine is already installed. after installing go to the dashboard.
4. Click "Manage Jenkins"
5. Click "manage credentials" here we will integrate aws with Jenkins.
6. Click below down arrow for adding new credentials
7. Click "Add credentials"
8. Select kind - AWS credentials option
9. You can give any id name. but note it somewhere because it will be used in the pipeline code as below. give some cool description
    
    credentials: 'jenkins-test'

10. Enter your access key and secret key. then click on create button.
11. Go to "Dashboard". Now we have to create a new bucket in AWS account so that we can upload a new file. go to S3
12. Click "Create bucket"
13. choose your region and give a unique name to your bucket. copy somewhere bucket name, we will use it later.
14. keep all default option
15. Click "Create bucket"
16. My bucket name is testing-jenkins123
17. Now we will create a pipeline Click "New Item"
18. Give a name, select pipeline then click ok
19. Scroll down to pipeline section.
20. **Paste below pipeline code but change some information - like credentials, region and bucket name. then click Save**

    pipeline{
        agent any

        stages{
            stage("Aws test credentials"){
                steps{
                    withAWS(credentials: 'your-id-name', region: 'your-region'){
                        sh 'echo "Hello DevOps" > hello.txt'
                        s3Upload (acl: 'Private' , bucket: 'your-bucket-name' , file: 'hello.txt')
                        s3Download(file:'downloaded.txt', bucket:'your-bucket-name', path:'hello.txt',force:true) 
                        sh "cat downloaded.txt"

                    }
                }
            }
        }
    }

[Jenkins Project: Upload file to s3](https://inilesh.hashnode.dev/jenkins-project-upload-file-to-s3)

## Restart

To restart Jenkins manually, you can use either of the following commands (by entering their URL in a browser):

`(jenkins_url)/safeRestart` - Allows all running jobs to complete. New jobs will remain in the queue to run after the restart is complete.

`(jenkins_url)/restart` - Forces a restart without waiting for builds to complete.

[How to restart Jenkins manually?](https://stackoverflow.com/questions/8072700/how-to-restart-jenkins-manually)
