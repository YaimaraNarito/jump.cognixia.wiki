# Assignment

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
