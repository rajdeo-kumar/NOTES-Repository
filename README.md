# NOTES-Repository
# NOTES-Repository is related to add meaningful information and issue triggering in production.

/*********************** GIT Related Issues ********************************************/

Query1 > When i commit the code it is not reflection current user commit. it is showing previous user commit id.
Response: This happens because Git is still configured with the old user's name and email on your local machine.
When you run git commit, Git doesn't look at who is logged into GitHub or what SSH key you are using; it strictly looks at your local user.name and user.email settings to stamp the author identity onto the commit.

Here is how you can check and fix this so your future commits show your correct identity.
Step 1: Check the current Git Identity
Open your terminal inside your project folder and run these two commands to see what identity Git is currently using:
	git config user.name
	git config user.email

Step 2: Update to your Identity
You can update this globally (for all projects on your laptop) or locally (just for this specific repository).
Option A: Fix it globally (Recommended)
If this is your personal laptop, set your identity globally so every new repository uses your name:
	git config --global user.name "Your New Name"
	git config --global user.email "your_email@example.com"

Option B: Fix it for this repository only
If you share this laptop and only want to change it for this specific project:
	# 1. Move into your git project directory
	cd path/to/your/git-repository

	# 2. Now run the command (it will work now)
	git config user.name "Your New Name"
	git config user.email "your_email@example.com"
	

/******************************************************************************************/
