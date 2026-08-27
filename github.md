


Scenario 1: You have a brand-new local folder 
If you built code locally on your computer using git init and want to link it to a blank repository you just built on GitHub, use the  command: 




git init
git remote add origin https://github.com




STEP 1: START FRESH FROM THE CLOUD

Before writing any code, make sure your local computer has the absolute latest version of the project.

git checkout master
git pull origin master

STEP 2: CREATE A FEATURE SANDBOX

Create and instantly switch onto your new isolated feature branch.

git checkout -b feature/my-new-feature

STEP 3: CODE AND SAVE CHECKPOINTS

Work inside VS Code. When you reach a good stopping point, bundle and permanently save your changes locally.

git add .
git commit -m "Add description of what you changed"

STEP 4: PUSH TO THE CLOUD

Upload your sandbox branch up to GitHub so it can be turned into a Pull Request.

git push origin feature/my-new-feature

STEP 5: MERGE ON GITHUB (WEB BROWSER)
Open your browser and go to your repository page on GitHub.
Click the green "Compare & pull request" banner at the top.
Click the "Create pull request" button.
Scroll to the bottom and click "Merge pull request".
Click "Confirm merge".
STEP 6: SYNC AND CLEAN UP LOCALLY

Switch back to your local master branch, pull down the official merged updates from the cloud, and delete the temporary sandbox branch to keep your workspace clean.

git checkout master
git pull origin master
git branch -d feature/my-new-feature


Tip: Once Step 6 is finished, you are perfectly synced and ready to jump right back to Step 1 for your next feature!