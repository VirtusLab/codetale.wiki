# CodeTale
## Instalation
### IntelliJ (2020.2+)
[Download](https://drive.google.com/drive/folders/1EAd6lPrquE9FOpr81JrAoLYfOrmsA3J2?usp=sharing) zip and install by `Help` -> `Find action` -> `Plugins`. Next click `Install plugin from disk` and choose downloaded zip.  
![Install plugin from disk](intellij-install-plugin-from-disk.png)
### VSCode
[Download](https://drive.google.com/drive/folders/1EAd6lPrquE9FOpr81JrAoLYfOrmsA3J2?usp=sharing) vsix and install by `Plugins` -> `More actions` -> `Install from VSIX` and choose downloaded package.  
![Install plugin from disk](vscode-install-plugin-from-disk.png)
## Configuration
Configuration file should be placed in root directory of project with name `.codetale.conf`. Below are example configs. Change in them branch name. During the first start you will have to log in to CodeTale app on GitHub and to permit access to system keychain. 
### Cloned (recommended)
CodeTale would clone repo and use it's local copy. Repo will be pulled every 15 minutes. 
```
lsp {
    discussions {
        providerType = "cloned-repository"
        repository {
            owner = "virtuslab"
            repository = "codetale-comments"
            branch = "Change it to one of branches in this repo"
            provider = "github"        
            hostUrl = "github.com"
        }
    }
}
```
### Remote
CodeTale would use remote repository, so it wouldn't checkout this repo locally, but would frequently access GitHub api.
```
lsp {
    discussions {
        providerType = "remote-repository"
        repository {
            owner = "virtuslab"
            repository = "codetale-comments"
            branch = "Change it to one of branches in this repo"
            provider = "github"        
            hostUrl = "github.com"
        }
    }
}
```
### Local
If you want to clone this repo manually and doesn't login. After clone, checkout to proper branch and set `directory`.
```
lsp {
    discussions {
        providerType = "local-directory"
        directory = "/path/to/comments"
    }
}
```