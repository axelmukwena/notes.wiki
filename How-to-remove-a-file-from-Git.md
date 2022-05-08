
```shell
$ find . -name FILENAME -print0 | xargs -0 git rm -f --ignore-unmatch
```
    
Add the file to `.gitignore`