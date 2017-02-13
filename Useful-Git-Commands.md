1. Set the .gitconfig file so commits appear as yourname instead of unknown <br>
git config --global user.name yourname <br>
2. Set the .gitconfig file so commits appear with your email address <br>
git config --global user.email youremail <br>
3. View remote branches: <br>
git branch -r <br>
4. Checkout a local copy of a remote branch: <br>
git checkout --track origin/[branchname] <br>
5. Rename a local branch: <br>
git branch -m [oldname] [newname] <br>
6. Delete a remote branch: <br>
git push origin --delete [branchname] <br>
7. Push a local branch to origin as remotebranchname: <br>
git push origin [localbranchname]:[remotebranchname] <br>
8. Clean dead branches out of origin: <br>
git remote prune origin <br>

9. Add tag to branch: <br>
git tag archive/[branchname] [branchname]
10. Check that new tag has been added locally: <br>
git tag
11. Push tag to archive: <br>
git push --tags <br>
or git push origin [tagname]
12. Delete branch remotely: <br>
git push origin --delete [branchname] <br> <br>
To recover an archived branch: <br>
git checkout -b [branchname] archive/[branchname]
<br><br>
also see: https://github.com/frc1678/robot-2015/wiki/How-to-Archive-a-Git-Branch

