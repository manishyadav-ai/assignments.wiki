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



*  Create the files
   * touch Code.txt Log.txt Output.txt



*  Initialize git
   * git init




*  Stage only code and output file and commit them
   *  git add code.txt output.txt
   *  git commit -m "Initial commit with code.txt and output.txt"


*  Connect with Github (remote repo)
   *  git remote add origin https://github.com/<your-username>/<repo-name>.git


*  Push to Github
  *  git branch -M main
  *  git push -u origin main


<img width="1555" height="437" alt="image" src="https://github.com/user-attachments/assets/7ea285df-763e-474f-a01f-c349f1348d5d" />






