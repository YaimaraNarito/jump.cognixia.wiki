# # Thus far we have learned about

* DevOps and SRE concepts
* Worked with git bash and GitHub
* Basic commands for git bash terminal learned so far include but are not limited to:
    * git push
    * git pull
    * git add .
    * git commit -m "message here"
    * git branch
    * git switch
    * git fetch
    * git status
    * git branch -a
    * git branch -r
    * git diff origin/main
    * git merge origin/main
    * git pull -u origin branch-name
    * git push --set-upstream origin new-branch

* Learned about local and remote repositories and their differences.

    * Also, how the two can be synced from the local machine with git bash, or remotely, through GitHub.
    * We can clone an existing repo and build upon it, or create a new one from scratch.

* Other topics include:

    * Commands
    * Branch creation
    * Text file creation and addition to the branch
    * Upstream
    * Issues creation

* Jenkins

    * Best practices:
		* Automate deployment
		* Proper monitoring system
		* Redundancy is necessary -- Different environments: Dev, UAT, Prod
		* Infrastructure as a code (SRE job)
                * Create environment on demand
    * Concepts:
                * Continuous Integration
		* Continuous Delivery
		* Continuous Deployment

    * Jenkins Installation and setup
    * Creation of new projects in Jenkins
    * Integrate Git repo with Jenkins              
    * Scheduling crontab
    
## 1. Create a GitHub issue for devops learning. Update the learning in your text file and keep updating the progress
	
          https://github.com/YaimaraNarito/jump.cognixia/issues/7 ----->>>>> Please, navigate to the link to see created Issue

## 2. Create private repo and establish the connection to work with private repo
   
          On the Git Bash:

	         $ ssh-keygen -t rsa
	         $ cat /c/Users/yaima/.ssh/id_rsa
	         $ cat /c/Users/yaima/.ssh/id_rsa.pub --> copy public key
			
          On GitHub:

	         Settings --> under the profile picture
	         SSH and GPG Keys
	         New SSH key --> name it --> paste pub. Key under the key field --> Add SSH key
			
         Back on the Git Bash terminal:
	       
                 $ ssh -T git@github.com
	         $ git clone git@github.com:YaimaraNarito/Private.git (get the ssh code from the "code" button in the GitHub)
	
## 3. Forking; fork my repo make the changes and create a pull request

         Go to https://github.com/SukeshAnchan/cognixia --> fork
                On forked:
                     Edit app-code file ("added new functions")
                     Commit changes with a title "New Functions"
                     Click "Commit changes" button
                     Go to Pull requests
                     New pull request
                     Create new pull request
                     Add title and/or a comment
                     Click "create pull request" button
		
## 4. setup upstream branches

	 Git branch branch-name --> create branch
 	 Git switch branch-name--> switch to new branch
	 Git push -u origin branch-name--> set upstream branch
		
## 5. Demonstrating git fetch and git pull

	 Git fetch --> Checks and retrieves the latest changes from the remote repo but does not transfer them.
	 Git pull --> fetch + merge | it retrieves the latest data and transfer changes from the remote into the local repo.
		
## 6. Document it and Share the wiki page with Sukesh Anchan
	
         --> Shared
         https://github.com/YaimaraNarito/jump.cognixia/wiki/GitHub-Assignment
