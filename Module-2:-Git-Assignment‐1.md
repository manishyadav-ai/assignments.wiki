** 1. Based on what you have learnt in the class, do the following steps:**
  * a. Create a new folder
  * b. Put the following files in the folder
    ● Code.txt
    ● Log.txt
    ● Output.txt
  * c. Stage the Code.txt and Output.txt files
  * d. Commit them
  * e. And finally push them to GitHub

**Solution**

* Create a new folder
  * mkdir my_project
  * cd my_project

<img width="1044" height="172" alt="image" src="https://github.com/user-attachments/assets/5d090b59-255b-4140-a0c9-32cb91d73dfa" />

*  Create the files
   * touch Code.txt Log.txt Output.txt

<img width="1158" height="109" alt="image" src="https://github.com/user-attachments/assets/82bea10e-e40b-41f1-8bb5-0766b7e1ebed" />

*  Initialize git
   * git init

<img width="1149" height="130" alt="image" src="https://github.com/user-attachments/assets/cc487bf7-022d-47b2-b29f-4e6a6746ddf6" />


*  Stage only code and output file and commit them
   *  git add code.txt output.txt
   *  git commit -m "Initial commit with code.txt and output.txt"
<img width="1154" height="492" alt="image" src="https://github.com/user-attachments/assets/d25e9914-b056-4ad0-9399-45eeee9c5567" />

*  Connect with Github (remote repo)
   *  git remote add origin https://github.com/<your-username>/<repo-name>.git

<img width="1306" height="80" alt="image" src="https://github.com/user-attachments/assets/05e3c3d7-687e-4df5-8295-0daf5186be49" />

*  Push to Github
  *  git branch -M main
  *  git push -u origin main

<img width="1304" height="659" alt="image" src="https://github.com/user-attachments/assets/79a9c497-8204-4bbc-9ba7-b464334ce7a6" />

<img width="1555" height="437" alt="image" src="https://github.com/user-attachments/assets/7ea285df-763e-474f-a01f-c349f1348d5d" />






