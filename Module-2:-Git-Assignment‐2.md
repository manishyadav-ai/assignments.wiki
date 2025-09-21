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

<img width="1050" height="667" alt="image" src="https://github.com/user-attachments/assets/93201dd9-6ef7-4f3b-9944-afc2545bfd88" />

*  2. Create 3 branches: develop, feature1, and feature2
   * git branch develop
   * git branch feature1
   * git branch feature2

<img width="1058" height="121" alt="image" src="https://github.com/user-attachments/assets/931ab026-f119-4d7f-82a1-a217fb95b025" />

*  3. In develop branch create develop.txt, do not stage or commit it
   * git checkout develop
   * touch develop.txt
   * (do not run git add or git commit here)

<img width="1577" height="109" alt="image" src="https://github.com/user-attachments/assets/53559c80-ea23-417a-b197-b663521888b6" />

*  4. Stash this file and check out to feature1 branch
   * git stash
   * git checkout feature1

<img width="1581" height="125" alt="image" src="https://github.com/user-attachments/assets/fb5474f7-9fcc-42e4-8b4f-36099c971911" />

*  5. Create new.txt file in feature1 branch, stage and commit this file
   * touch new.txt
   * git add new.txt
   * git commit -m "Add new.txt in feature1 branch"

<img width="1622" height="476" alt="image" src="https://github.com/user-attachments/assets/1ea0e4a7-ef5f-4eb7-a3c6-a706557097e7" />

*  6. Checkout to develop, unstash this file and commit
   * git checkout develop
   * git stash pop
   * git add develop.txt
   * git commit -m "Add develop.txt in develop branch"

<img width="1609" height="543" alt="image" src="https://github.com/user-attachments/assets/4ca72e77-c623-42db-a398-71ed010684c8" />

