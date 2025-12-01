Beginner's Guide to Git and GitHub
This guide explains the basic steps needed to install Git and save ("commit") your web application code to a shared online repository (like GitHub).
Step 1: Install Git
Git is a program that runs locally on your computer.
	1	Download and Install: Go to the official Git website and download the version for your operating system (Windows, Mac, or Linux).
	2	Installation: Follow the default installation settings. You typically don't need to change anything unless you are an advanced user.
	3	Find the Terminal: After installation, you will use a command-line interface:
	◦	Windows: Use the Git Bash program (installed with Git).
	◦	Mac/Linux: Use the default Terminal app.
Step 2: Set Up an Online Repository (GitHub)
To share and deploy your code, you need a public place to store it. We will use GitHub as the example.
	1	Create a GitHub Account: If you don't have one, sign up for a free account on GitHub.com.
	2	Create a New Repository:
	◦	Log in and click the + icon in the top right, then select New repository.
	◦	Give it a name (e.g., business-blueprint).
	◦	Check the box to Initialize this repository with a README (this makes the first steps easier).
	◦	Click Create repository.
Step 3: Connect Your Computer to the Repository
Now we "clone" the empty online repository to your local computer.
	1	Get the URL: On your new GitHub page, click the green Code button and copy the HTTPS URL (it will look something like https://github.com/yourusername/business-blueprint.git).
	2	Open Terminal/Git Bash: Navigate to the folder where you want to store your project using the cd (Change Directory) command. # Example: navigate to your Documents folder
	3	cd Documents
	4	
	5	
	6	 
	7	Clone the Repository: Run the git clone command using the URL you copied. git clone [https://github.com/yourusername/business-blueprint.git](https://github.com/yourusername/business-blueprint.git)
	8	
	9	
	10	  This creates a new folder on your computer named business-blueprint.
	11	Move Into the Folder: cd business-blueprint
	12	
	13	
	14	 
Step 4: The Core Git Workflow (Add, Commit, Push)
This is the repeating process you use to save your work. Git has three critical states or "areas" for your files:
	1	Working Directory: Where you currently edit files on your computer.
	2	Staging Area: A preparatory area where you select exactly which changes you want to include in your next save.
	3	Local Repository: Where the saved snapshot (the "commit") is stored on your local machine.
	4	Remote Repository (GitHub): Where the saved snapshots are sent for storage and collaboration.
Step 4A: Adding the Web App Code
Move your generated index.html file into the business-blueprint folder you just cloned.
Step 4B: Stage the Changes (git add)
This tells Git, "I'm ready to include all these new files and changes in my next save."
# This command stages ALL changes in the current folder.
git add .


Step 4C: Save the Snapshot (git commit)
This is the actual saving step. It creates a permanent snapshot in your local history. You must include a descriptive message (-m) explaining what you did.
# The commit message explains what changes you saved.
git commit -m "Initial commit of The Business Blueprint dashboard"


Step 4D: Upload to GitHub (git push)
This command takes your saved local history (the commit) and uploads it to the remote repository on GitHub.
# Send the changes to the 'origin' remote branch named 'main'
git push origin main


(Note: You may need to use master instead of main depending on your repository settings.)
Congratulations! If successful, your code is now saved on GitHub, and you're ready to connect it to a deployment service.
