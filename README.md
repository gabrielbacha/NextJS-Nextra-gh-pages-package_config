1. Copy next.config.js
    a. In `assetPrefix`, replace `$REPO` with your repository name
    b. Delete the `titleSuffix: titleSuffix,` line (it is not defined, so the build fails)
2. Copy .github directory
3. Run code
```
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/gabrielbacha/REPO
git push -u origin main
```
4. In Github go to Settings>Pages>Deploy>Source:Github Actions
5. Check run in Actions tab

