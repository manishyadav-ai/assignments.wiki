**Problem Statemtn**

*  1. Create a Git working directory with feature1.txt and feature2.txt in the master branch 
*  2. Create 3 branches develop, feature1 and feature2 
*  3. In develop branch create develop.txt, do not stage or commit it 
*  4. Stash this file and check out to feature1 branch 
*  5. Create new.txt file in feature1 branch, stage and commit this file 
*  6. Checkout to develop, unstash this file and commit 
*  7. Please submit all the Git commands used to do the above steps

**Solution**

*  1. Create a Git working directory with feature1.txt and feature2.txt in the master branch
   * mkdir git_working_dir
   * cd git_working_dir
   * git init
   * touch feature1.txt feature2.txt
   * git add feature1.txt feature2.txt
   * git commit -m "Add feature1.txt and feature2.txt in master branch"


*  2. Create 3 branches: develop, feature1, and feature2
   * git branch develop
   * git branch feature1
   * git branch feature2


*  3. In develop branch create develop.txt, do not stage or commit it
   * git checkout develop
   * touch develop.txt
   * (do not run git add or git commit here)


*  4. Stash this file and check out to feature1 branch
   * git stash
   * git checkout feature1


*  5. Create new.txt file in feature1 branch, stage and commit this file
   * touch new.txt
   * git add new.txt
   * git commit -m "Add new.txt in feature1 branch"


*  6. Checkout to develop, unstash this file and commit
   * git checkout develop
   * git stash pop
   * git add develop.txt
   * git commit -m "Add develop.txt in develop branch"
