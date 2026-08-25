Exercise A: User Manual Procedure
Creating and Activating a Python Virtual Environment and Installing a Package
Prerequisites
Before starting, make sure you have:
A Windows computer.
Python installed on the computer.
Command Prompt or PowerShell.
Basic knowledge of opening a terminal and entering commands.
An internet connection for installing the package.
A project folder where the virtual environment will be created.
Procedure
Step 1: Open PowerShell.
Expected result: PowerShell opens and displays a command prompt.
Step 2: Navigate to your project folder.
cd Desktop\python_project

Expected result: The terminal location changes to the python_project folder.
Step 3: Create a virtual environment.
python -m venv venv

Expected result: A new folder named venv appears inside the project folder.
Step 4: Activate the virtual environment.
.\venv\Scripts\Activate.ps1

Expected result: (venv) appears at the beginning of the PowerShell prompt.
Step 5: Install the requests package.
pip install requests

Expected result: PowerShell reports that the requests package and its dependencies were successfully installed.
Step 6: Verify that the package is installed.
pip show requests

Expected result: PowerShell displays information about the installed requests package, including its version and installation location.
Step 7: Deactivate the virtual environment.
deactivate

Expected result: The (venv) label disappears from the PowerShell prompt.
Screenshot Description
Include a screenshot of PowerShell after activating the virtual environment and installing the package. The screenshot should show (venv) at the beginning of the command prompt and the successful output from pip install requests.
Troubleshooting
Common error: PowerShell does not allow the activation script to run.
If you receive an error stating that script execution is disabled, open PowerShell and run:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

Confirm the change when prompted, then run:
.\venv\Scripts\Activate.ps1

The virtual environment should then activate and (venv) should appear in the terminal prompt.
