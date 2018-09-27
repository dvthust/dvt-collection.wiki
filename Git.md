### 
* [Dealing with line endings](https://help.github.com/articles/dealing-with-line-endings/)
* binary Git will understand that the files specified are not text, and it should not try to change them. The binary setting is also an alias for -text -diff.[->](https://superuser.com/questions/882691/atlassian-sourcetree-how-to-change-line-endings-globally)
* Lấy lại stash đã xoá : git fsck -> find dangling objects -> git show <ID> ->  display relevant info about an object and decide whether it's the one you're looking for -> git stash apply {commit#}
* [How To Set Up Automatic Deployment with Git with a VPS](https://www.digitalocean.com/community/tutorials/how-to-set-up-automatic-deployment-with-git-with-a-vps)