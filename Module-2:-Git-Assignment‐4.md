**Problem Statement**

* 1. Put master.txt on master branch, stage and commit 
* 2. Create 3 branches: public 1, public 2 and private 
* 3. Put public1.txt on public 1 branch, stage and commit 
* 4. Merge public 1 on master branch 
* 5. Merge public 2 on master branch 
* 6. Edit master.txt on private branch, stage and commit 
* 7. Now update branch public 1 and public 2 with new master code in private 
* 8. Also update new master code on master 
* 9. Finally update all the code on the private branch

**Solution**

* 1. Put master.txt on master branch, stage and commit
  * git checkout master
  * touch master.txt
  * git add master.txt
  * git commit -m "Add master.txt on master branch"

* 2. Create 3 branches: public 1, public 2, and private
  * git branch "public 1"
  * git branch "public 2"
  * git branch private

* 3. Put public1.txt on public 1 branch, stage and commit
  * git checkout "public 1"
  * touch public1.txt
  * git add public1.txt
  * git commit -m "Add public1.txt in public 1 branch"

* 4. Merge public 1 into master branch
  * git checkout master
  * git merge "public 1"

* 5. Merge public 2 into master branch
* (Assuming public 2 has no changes yet, this will be a fast-forward merge. If it has changes, they’ll merge normally.)

  * git merge "public 2"

* 6. Edit master.txt on private branch, stage and commit
  * git checkout private
  *edit master.txt manually
  * git add master.txt
  * git commit -m "Update master.txt in private branch"

* 7. Update branch public 1 and public 2 with new master code from private
* (We assume you want to bring private changes into public 1 and public 2.)

* Update public 1:
  * git checkout "public 1"
  * git merge private

* Update public 2:
  * git checkout "public 2"
  * git merge private

* 8. Update new master code on master
  * git checkout master
  * git merge private

* 9. Finally update all the code on the private branch
* (Bring latest master into private to ensure it has everything)
  * git checkout private
  * git merge master

<img width="1587" height="383" alt="image" src="https://github.com/user-attachments/assets/707139eb-cb43-4133-bde2-c92890e2f3fa" />

<img width="1589" height="1067" alt="image" src="https://github.com/user-attachments/assets/6f499d91-d246-4d0b-b1ca-11318072b818" />
