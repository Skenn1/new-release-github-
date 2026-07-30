# new-release-github-
echo "# new-release-github-" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:Skenn1/new-release-github-.git
git push -u origin main
