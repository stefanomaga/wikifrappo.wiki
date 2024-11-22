# JENKINS

## Bitbucket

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