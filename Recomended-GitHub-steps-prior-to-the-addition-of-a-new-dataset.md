1) Fork this GitHub repo into your own GitHub space

2) Clone the forked repo onto your local machine <br>
    e.g. git clone git@github.com:plantphys/gsti.git
    
    OR
    
    e.g. gh repo clone plantphys/gsti

3) Define the upstream repository <br>
    e.g. git remote add upstream git@github.com:plantphys/gsti.git

4) Ensure you are starting with the "main" branch in your cloned repo and make sure it is up to date <br>
    e.g. git checkout main && git pull upstream main
 
6) Create a new branch and give it a descriptive branch name <br>
    e.g. git checkout -b branchname
    
7) Work on your branch, commit changes, keep a changelog 

8) Push this branch to your GitHub space <br>
    e.g. git push origin branchname
    
9) Submit a pull request

10) After the PR is merged, delete the branch on github and locally <br>
    e.g. git push origin --delete branchname <br>
    
    and then to delete local branch <br>
    
    e.g. git branch -D branchname