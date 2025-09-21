**Problem Statement**

* 1. Create a Git Flow workflow architecture on Git
* 2. Create all the required branches
* 3. Starting from the feature branch, push the branch to the master, following the architecture
* 4. Push a urgent.txt on master using hotfix

**Solution**

* 1. Initialize Git repo and create Git Flow architecture
* Git Flow uses these main branches:
* master → production-ready code
* develop → integration branch for features
* feature/* → feature branches
* release/* → release preparation branches
* hotfix/* → urgent fixes on master
  * mkdir gitflow_project
  * cd gitflow_project
  * git init

* 2. Create main branches: master and develop
  * git checkout -b master
  * touch README.md
  * git add README.md
  * git commit -m "Initial commit on master"
  * git checkout -b develop

* 3. Create a feature branch, commit, and merge into develop
  * git checkout -b feature/login
  * touch login.txt
  * git add login.txt
  * git commit -m "Add login feature"

* Merge feature into develop
  * git checkout develop
  * git merge feature/login

* 4. Merge develop into master via release branch (optional in Git Flow)
  * git checkout -b release/1.0 develop
  * Make any release-specific changes here if needed
  * git checkout master
  * git merge release/1.0

* Also update develop to include release changes
  * git checkout develop
  * git merge release/1.0

* 5. Push branches to GitHub
  * git remote add origin https://github.com/<username>/<repo>.git
  * git push -u origin master
  * git push -u origin develop
  * git push -u origin feature/login
  * git push -u origin release/1.0

* 6. Hotfix: Push urgent.txt directly to master
  * git checkout master
  * git checkout -b hotfix/urgent
  * touch urgent.txt
  * git add urgent.txt
  * git commit -m "Add urgent.txt via hotfix"
  * git checkout master
  * git merge hotfix/urgent
  * git push origin master

<img width="2192" height="1116" alt="image" src="https://github.com/user-attachments/assets/40fc4649-e08c-47ed-a519-a8d57a2a9b47" />
