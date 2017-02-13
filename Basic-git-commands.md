## Very basic
### Adding a file
git status  
git add file.txt  
git -m "Message" file1.txt  
git commit file1.txt  
\<...\>  
git -am "message" file1.txt  
git log  
\<...\>  
Rolling back: git checkout \<sha\>  

### Clone the entire base
git clone \<https://bla\>  
\<edit\>  
### Push the modifications
git push orign master  

### Clone only the diff
\<edit ailleurs\>  
git pull \<https://bla\>  

## Branching
### Very basic
Display: git branch  
Create branch: git branch mybranch  
git branch  
git checkout mybranch  
git branch  

### Merging
git checkout \<main branch to modify\>  
git merge \<branch to add to the main branch\>  
\<edit file\>
git commit

## Info about modif
git blame  
git show 

## Do not add some files
vi .gitignore  
\<list 1 file per line\>  
\<add or don't add .gitignore\>  
\<rep1/rep2/myfile\>  

## Avoid unnecessary commits
git stach 
\< work an the current unmodified version\>  
git commit -am "Changes" \<do not forget !\>  
git stach pop \<remove any temporary changes or use git\> stach apply \<keep the changes\>  
\<back again on the unfinished work version\>  
