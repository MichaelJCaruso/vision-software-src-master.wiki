# Merging the 8.0 and 8.1 Source Trees

### Done once:
```
git remote add vision-software-src-master https://github.com/.../vision-software-src-master
```

### Push from updated embedded sub-tree to software-src-master:
```
git subtree push --prefix=software/src/master vision-software-src-master push-YYYY-MM-DD
```
followed by appropriate merging

### Pull from updated software-src-master to embedded sub-tree:
```
git subtree pull --squash --prefix=software/src/master software-src-master master
```