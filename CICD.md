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

## Restart

To restart Jenkins manually, you can use either of the following commands (by entering their URL in a browser):

`(jenkins_url)/safeRestart` - Allows all running jobs to complete. New jobs will remain in the queue to run after the restart is complete.

`(jenkins_url)/restart` - Forces a restart without waiting for builds to complete.

[How to restart Jenkins manually?](https://stackoverflow.com/questions/8072700/how-to-restart-jenkins-manually)
