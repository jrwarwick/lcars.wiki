###  quality control testing tools and techniques:
find "undefined" classes:
https://gist.github.com/kdzwinel/426a0f76f113643fa285
  but maybe fork that and have it ignore *-audio classes, since they would not normally have any visual style rules associated.


Probably just needs to be a gist, but anyway, here is (note, upstream) 
### gh-pages update/refresh procedure:

```
pushd $(git rev-parse --show-toplevel)

git fetch
git checkout master
git pull

git branch -vv ; git status -vv
git worktree add ./gh-pages upstream/gh-pages
cd gh-pages
git checkout -b refresh-gh-pages
git branch -vv
cd ..

cp LICENSE README.md gh-pages/
cd lcars
cp -rp audio/ css/ img/ js/ index.html ../gh-pages/
cd ../gh-pages/
# git diff #?
git add *
git status 

git commit -m "github.io repository page refresh including audio module, SVG geometry, colors expansion, and doc/demo fixes."
git push origin refresh-gh-pages

cd ..
git worktree remove ./gh-pages
popd
```