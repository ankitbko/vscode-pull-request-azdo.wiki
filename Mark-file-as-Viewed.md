# Context

When reviewing a large PR, it is helpful to track which file has been reviewed. Azure DevOps gives a feature to mark file as "Viewed". The challenge however, is that AzDO does not expose relevant APIs to mark a file as reviewed. This feature request was tracked at [ankitbko/vscode-pull-request-azdo#7](https://github.com/ankitbko/vscode-pull-request-azdo/issues/7). 

# Feature

This extension supports marking file as reviewed in a PR independent of AzDO. The extension does so by maintaining a map of files reviewed keyed by its SHA in a PR which is persisted in the workspace using VS Code Memento API. This means that the information of which files have been reviewed is not integrated with AzDO. The extension uses file's SHA as the key instead of file name so that if the file changes then the file will show as not reviewed.

To mark a file as reviewed, click on the *tick* icon on the file as shown on image below.
![image](https://user-images.githubusercontent.com/3169316/115989976-92412e00-a5de-11eb-985a-3451fb9ed4a1.png)

Once the file has been marked as reviewed a *tick* icon will show up and a new button will be visible to reset the viewed status.
![image](https://user-images.githubusercontent.com/3169316/115990063-ec41f380-a5de-11eb-9956-c84cc560b04f.png)