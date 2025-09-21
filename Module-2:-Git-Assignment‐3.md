**Problem Statement**

* 1. Create a Git working directory, with the following branches: ● Develop ● F1 ● f2 
* 2. In the master branch, commit main.txt file 
* 3. Put develop.txt in develop branch, f1.txt and f2.txt in f1 and f2 respectively 
* 4. Push all these branches to GitHub 
* 5. On local delete f2 branch 
* 6. Delete the same branch on GitHub as well

**Solution**

*  1. Create a Git working directory with branches: develop, f1, f2
   * mkdir git_working_dir
   * cd git_working_dir
   * git init
   * git branch develop
   * git branch f1
   * git branch f2

*  2. In the master branch, commit main.txt
   * touch main.txt
   * git add main.txt
   * git commit -m "Add main.txt in master branch"

*  3. Put develop.txt in develop branch, f1.txt and f2.txt in f1 and f2 respectively
   * Develop branch:
   * git checkout develop
   * touch develop.txt
   * git add develop.txt
   * git commit -m "Add develop.txt in develop branch"

 * F1 branch:
   * git checkout f1
   * touch f1.txt
   * git add f1.txt
   * git commit -m "Add f1.txt in f1 branch"

 * F2 branch:
   * git checkout f2
   * touch f2.txt
   * git add f2.txt
   * git commit -m "Add f2.txt in f2 branch"

<img width="1580" height="1252" alt="image" src="https://github.com/user-attachments/assets/776c3c5f-8675-4728-942e-cbee8299c99f" />

*  4. Push all these branches to GitHub
*  (Replace <your-username> and <repo-name> with your repo URL)
   * git remote add origin https://github.com/<your-username>/<repo-name>.git
   * git push -u origin master
   * git push -u origin develop
   * git push -u origin f1
   * git push -u origin f2

<img width="2174" height="945" alt="image" src="https://github.com/user-attachments/assets/e08d8e14-06c7-4f92-87a3-845ac24c00c7" />

*  5. On local delete f2 branch
   * git checkout master   # switch to another branch first
   * git branch -d f2

*  6. Delete the same branch on GitHub
   * git push origin --delete f2

<img width="2223" height="788" alt="image" src="https://github.com/user-attachments/assets/d69a2411-e271-4f64-81bf-1b1ea084f3f5" />
