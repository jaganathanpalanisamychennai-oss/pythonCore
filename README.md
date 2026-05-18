**#Steps to create Python Project (Theory)**
1. Install required python versions 
2. create python project in vscode 
3. setup python virtual enviornment with relevant version of python
4. activate the python virtual environment
5. comeup with requirement.txt with all the libraries relevant to the project
6. install required libraries using pip based on requirements.txt
7. integrate with project or workspace with Git


**##Steps to create Python Project (Practical) - Windows **

1. Install ptyon version 3.12 and added the directory to the PATH env variable 
 C:\Users\<>\AppData\Local\Programs\Python\Python312
 
2. Create a folder pythonCore and access that using vscode 

3. In terminal, py -0 to list the installed python versions 

4. Run below command to create the virtual enviornment using python 3.12 version
	py -3.12 -m venv pythonCore_env

5. Activate the python virtual environment
	.\pythonCore_env\Scripts\activate.ps1 ( make sure termial uses powershell )
	
6. create requirements.txt in the home folder ( project folder) and add any libaries required for the project

7. Run requirements.txt to install the listed libraries in the file by running the below command 

	 pip install -r .\requirements.txt 
	 
**###Steps to integrate with Git **

i. Create a local git repository 
	1. git init
	2. git add README.md
	3. git commit -m "Initial Commit"
	4. git branch -M master

ii. push an existing local repository to remote github

	5. git remote add origin https://....
	6. git push -u origin master 


Steps to create Python Project (Theory)
1. Install required python versions 
2. create python project in vscode 
3. setup python virtual enviornment with relevant version of python
4. activate the python virtual environment
5. comeup with requirement.txt with all the libraries relevant to the project
6. install required libraries using pip based on requirements.txt
7. integrate with project or workspace with Git


Steps to create Python Project (Practical) - Windows 

1. Install ptyon version 3.12 and added the directory to the PATH env variable 
 C:\Users\<>\AppData\Local\Programs\Python\Python312
 
2. Create a folder pythonCore and access that using vscode 

3. In terminal, py -0 to list the installed python versions 

4. Run below command to create the virtual enviornment using python 3.12 version
	py -3.12 -m venv pythonCore_env

5. Activate the python virtual environment
	.\pythonCore_env\Scripts\activate.ps1 ( make sure termial uses powershell )
	
6. create requirements.txt in the home folder ( project folder) and add any libaries required for the project

7. Run requirements.txt to install the listed libraries in the file by running the below command 

	 pip install -r .\requirements.txt 
	 
**Steps to integrate with Git **

i. Create a local git repository 
	1. git init
	2. git add README.md
	3. git commit -m "Initial Commit"
	4. git branch -M main

ii. push an existing local repository to remote github

	5. git remote add origin https://github.com/jaganathanpalanisamychennai-oss/pythonCore.git
	6. git push -u origin main
