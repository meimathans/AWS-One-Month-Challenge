### **Now we found the exact problem! Your Git configuration is pointing to a non-existing E:/ drive.**

### **We need to remove this incorrect setting and make D:/ your Git working directory.**

### 

### **1.Remove the incorrect working-tree setting :**

##### &#x09;*git config --unset core.worktree*



### ***2.Check your Git repository :***

##### &#x09;*git rev-parse --show-toplevel*





### 

### ***Pushing Folder to GitHub from local :***

##### &#x09;*git add Budget-Creation/*



### ***Pull the latest GitHub changes :***

##### &#x09;*git pull origin master --allow-unrelated-histories*









##### *git remote add origin https://github.com/meimathans/Git--Commands.git*

