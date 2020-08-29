## Commonly Asked Questions

Here you will find commonly asked questions as well as insightful information to the project.

### Table of Contents

- [How to use script](https://github.com/devnetkc/wordpress-ssh-git-ci/wiki/FAQ#how-to-use-script)
- [Exit Error Message Numbers](https://github.com/devnetkc/wordpress-ssh-git-ci/wiki/FAQ#exit-error-message-numbers)

---

### How to use script

````cmd
bash ~/wp-git-sync.sh \
  -b sgLive \
  -d sgStage \
  -g $(DevOpsHost)wordpress-ssh-git-ci \
  -p /home/username/public_html/wp-git-sync \
  -t $(DevOpsToken) \
  -u $(DevOpsTokenUser)
````

#### Azure Pipeline

YAML Example:  
*note: This example uses Azure Key store variables*

````yaml
steps:
- task: SSH@0
  displayName: pushChanges
  inputs:
    sshEndpoint: 'agent-to-siteground'
    commands: 'bash ~/wp-git-sync.sh \
    -b sgLive \
    -d sgStage \
    -g $(DevOpsHost)wordpress-ssh-git-ci \
    -p /home/username/public_html/wp-git-sync \
    -t $(DevOpsToken) \
    -u $(DevOpsTokenUser)'
````

Classic Editor Example:

![PipelineScreen](https://github.com/devnetkc/readme-assets/raw/master/Images/Azure-Pipeline-Example.png)

Console Log:

![WordPress-SSH-Git-CI](https://github.com/devnetkc/readme-assets/raw/master/Images/WordPress-SSH-Git-CI.png)

---

### Exit Error Message Numbers

Currently, not all of these numbers are being used; however, they were at one time or are planned to be used in the future.

````bash
## ERROR CODES EXPLAINED
### ERROR 2 = Missing required parameter option.
### ERROR 3 = Stopping for human intervention.
### ERROR 4 = Repository needs synced before it can pull changes.
````
