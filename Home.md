**SprintFlow** is small-scale git flow (not THE "GitFlow") handling cooperation of teams on the same project during the scrum sprint.

SprintFlow can be used inside the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow) or [Feature brach workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow).

## REASONING

* with higher number of developers/teams in sprint you cannot:
     * provide resources, ENVs, databases (with prod data) for all feature branches
     * run all the CI (continous integration) things on all the feature branches
     * figure out during planning who will conflict with who

* developers actually want to play and create mess in their feature branches and don't want CI tools to be run on them even in remotes cos they want to back up. Running the CI tools on all the "experiments" is meaningless

* if you develop in separate feature branches which do not connect during the sprint you hit the conflicts when it's too late - at the end of the sprint. That might ruin whole sprint or require additional commits to the develop/master branch because one of conflicting branches has already been pushed

* it much better to fail-fast - hit the conflicts during sprint and not at the end of it, cos it gives you time to code-review, test and code-analyze resolved-conflicts code

* when you have separated people doing merges you are actually putting the responsibility for resolving conflicts on their arms

* if all developers develop in the same branch it leads to chaos (too many pushes, you cannot rewrite history, one task waits for the other when merging, clear separation of tasks missing)

* when suddenly in the middle of sprint developers need hotfix from release branch it's not good idea let them cherry-picking the hotfix commit directly into their feature branches

* with SprintFlow you can fast-forward merge all the one-commit feature implementation already tested together and achieve one-line history master/develop branch


## SprintFlow solution


1. At the begging of the Sprint the sprint_branch is created for each project in your company. (Either you do it from **master** or **develop** branch)

    ```git checkout -b sprint_22```

    _let's say we have sprint 22._

2. Commit and push all the needed changes for that specific sprint common for all feature branches (like increase the version of Spring lib or so)
     
3. Change the version of project and subprojects/submodules to sprint version

    ```mvn versions:set -DnewVersion=022-0-SNAPSHOT versions:commit```     
    ```git commit -m '[version] 022-0-SNAPSHOT'```    
    ```git push```

    **THIS COMMIT BECOMES STARTING COMMIT FOR THE FEATURE BRANCHES !!!**

4. As a developer create feature branch from #STARTING_COMMIT

    ```git checkout -b feature_123 #STARTING_COMMIT```     
    _let's say you implement task 123_
      
5.  Change the version of project and subprojects/submodules to feature version
 
    ```mvn versions:set -DnewVersion=022-123-0-SNAPSHOT versions:commit```     
    ```git commit -a '[version] 022-123-0-SNAPSHOT'```     
    ```git push```       
   
     
6. Develop your task, go wild, do whatever you want and once you think you have finished your task, squash it into one simple commit with interactive rebase so in your feature branch you should have 2 commits: one version commit and one implementation commit

    ```git rebase -i #STARTING_COMMIT```    
    follow the instructions - basically write 'f' at the begginng of the lines you want to squash     
    ```git push --force```     
    ```git log```     
    ```
    commit abd678b1a67f909c076866b56e145e6b62cda2ed

    Author: Martin Tlachac <tlachy@gmail.com>      
    Date:   Mon Mar 6 16:48:36 2017 +0100       
    [JIRA-123] Customer can now login with thought       

    commit dd84b0fdf16b78c34382197eb7e08217230e51d1      
    Author: Martin Tlachac <tlachy@gmail.com>     
    Date:   Mon Mar 6 15:49:29 2017 +0100     

    [version] 022-123-0-SNAPSHOT     

    commit 76c3d97bda5a32e919bbcf851155411aed684ee3     
    Author: Jenkins <jenkins@company.net>     
    Date:   Thu Mar 2 00:07:19 2017 +0100     

    [version] 022-0-SNAPSHOT
```
     
7. Do rebase on your sprint branch, fast-forward merge your feature branch to sprint branch, remove your version commit and push local sprint branch to remote     
    ```git checkout feature_123```     
    ```git rebase sprint_22```      
    ```git checkout sprint_22```     
    ```git merge --ff-only feature_123```         
    ```git rebase -i HEAD~3```    
    write 'd' in front of the "[version] 022-123-0-SNAPSHOT" commit     
    ```git push```
     
8. Reset your feature branch
    ```git reset --hard origin/feature_123```   
     
9. Your CI (continuous integration) server should detect the push, build your project from sprint_22 branch, run some code analysis tools, run some junit and integ tests, deploy it and run some end-to-end tests and let you and maybe your manual testers know how it all happend
    
10. If you have found out that you have to change your code in feature branch drop your commit from sprint_22 branch and start again from point 6.

    ```git checkout sprint_22```      
    ```git rebase -i #STARTING_COMMIT```     
    write 'd' in front of the "feature_123" commit      
    ```git push --force```      
    **GO TO THE POINT 6.**
      
11. If all works submit the pull request of **feature_123** into **master/develop**.       
**If have found out that you have to change your code based on code review comments go the the point 6.**


## CONFLICTS

If you hit conflict at point **7.Do rebase on your sprint branch** you should immediately know with what feature branch your are conflicting. You should consult conflict with the owner of the other feature branch and either:

* you, him/her or both of you should change the code so that you want get conflicts and **start from point 6.**
* join your feature branches into one and start from and **start from point 6.** or maybe create new feature branch named "feature_123_and_124"

## Hotfixes

This workflow can nicely recover from hot-fixes suddenly (in the middle of the sprint) needed in the feature branches. Just rebase sprint branch on master/develop and then tell all to rebase their feature branches on #STARTING_COMMIT again








