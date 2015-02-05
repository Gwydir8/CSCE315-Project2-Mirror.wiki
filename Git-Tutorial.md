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
