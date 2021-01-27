Suppose we have a PR raised from `topic` branch to `master`. 
```
          A---B---C topic
         /
    D---E---F---G master
```

A diff calculation in git is between two commits. An obvious choice for one of them is the HEAD of the branch *from* which PR is raised. In this case its commit **C** in *topic* branch. With the other commit we have 2 choices - 

#### 1. HEAD of target branch
An obvious choice to calculate diff against is HEAD of the branch *to* which PR is raised. In the example it is commit **G** in *master* branch. Comparing diff between commit **C** and commit **D** gives us *true* diff. Its the exact difference between current state of two branches. In git you can get this diff by following command (two dot notation):

```sh
git diff master..topic
```

#### 2. Merge Base
Another choice is [merge-base](https://git-scm.com/docs/git-merge-base). A *merge-base* is most recent common ancestor between two commits. In above example it is commit **E**, the commit from where the *topic* branched off. Diffing with this commit gives us all changes made to the PR since it branched from *main*. In git you can get this diff by (three dot notation):

```sh
git diff master...topic
```

### What does AzDO uses?
Azure DevOps uses **merge-base** to display diff. Currently there is no option to configure this in AzDO.

### What does other source control services do?
Github also uses merge-base to show diff. However Bitbucket and Gitlab are moving away from merge-base to HEAD of target branch. So there does not seem to be consensus in industry regarding this.

### What this extension does?
There have been many request in uservoice of AzDO for support of showing diff based on HEAD of target. So I decided to support both the mode. By default the extension uses *merge-base*, however you can change this by setting `azdoPullRequests.diffBase` to *head*.