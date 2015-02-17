#Git Tutorial

##How to Clone Repository
```bash
mkdir -p ~/CSCE315
# This creates a local repository 
git clone git@github.tamu.edu:gwydir8/CSCE315-Project2.git ~/CSCE315/Project2
```

##How to commit updates
```bash
# Before Editing, pull
git pull
# Make edits to file1.cc file2.h
...
# stage files
git add file1.cc file2.h
# commit files with message!
git commit -m "I changed this and this"
# push files to github
git push
```

##How to add a hook
```bash
#cd to project
cd CSCE315-Project2
# create pre-push file
touch .git/hooks/pre-push
# edit pre-push
vim/nano/whatever .git/hooks/pre-push
# copy and paste the following file
```

```bash
#!/bin/bash 

CMD="/bin/sh build.sh" # Command that runs your tests
protected_branch='master'

# Check if we actually have commits to push
commits=`git log @{u}..`
if [ -z "$commits" ]; then
    exit 0
fi

current_branch=$(git symbolic-ref HEAD | sed -e 's,.*/\(.*\),\1,')

if [[ $current_branch = $protected_branch ]]; then
    cd engine
    $CMD
    RESULT=$?
    if [ $RESULT -ne 0 ]; then 
        echo "Buid Failed -- Cannot Push"
        exit 1
    fi
fi
exit 0
```
