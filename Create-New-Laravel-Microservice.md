### Step 1
Create a new `ms-?` GitHub repository, provide `? Microservice` description and select _only_ the README.md option.

### Step 2
Create the base Laravel folder on your local computer `mkdir ~/Laravel` (if it does not already exist).

### Step 3
Move into the base Laravel folder `cd ~/Laravel` and clone the new repo `git clone git@github.com:TechnologyAdvice/ms-?.git`

### Step 4
Still in the same folder `cd ~/Laravel`, run `laravel new ms-? --force`

### Step 5
Move into repo folder `cd ~/Laravel/ms-?`, commit files `git add . && git commit -m "Initial Laravel Project"` and push to GitHub `git push`

### Step 6
Update new project from ms-template repo...
```
cd ~/Laravel/ms-? && rm -rf *
cd ~/Laravel/ms-template
git checkout master
git pull origin master
cd ~/Laravel
cp -pR ms-template/* ms-?
cp -pR ms-template/.fargate ms-?
cp -pR ms-template/.github ms-?
cp -p ms-template/.babelrc ms-?/
cp -p ms-template/.codeclimate.yml ms-?/
cp -p ms-template/.dockerignore ms-?/
cp -p ms-template/.env ms-?/
cp -p ms-template/.env.example ms-?/
cp -p ms-template/.env.travis ms-?/
cp -p ms-template/.eslintrc.js ms-?/
cp -p ms-template/.gitignore ms-?/
cp -p ms-template/.php_cs.dist ms-?/
cp -p ms-template/.stylelintrc.json ms-?/
cp -p ms-template/.travis.yml ms-?/
cd ms-?
git add .
git rm .editorconfig
git rm template-art.txt
```
... and then `git commit -m "Update from ms-template"` and push to GitHub `git push`

### Step 7
Update MS-Template with `ms-?`, run customized `ms-auto-all.sh` (for just `ms-?` on `master` without committing or a new PR). Apply customizations to new project, then `git add . && git commit -m "Add customizations"` and push to GitHub `git push` 

### Step 8 
Update ms-template (with final changes to be committed) and build-ms repos with new Microservice

### Step 9 
Create `staging` branch and setup GitHub, TravisCI and CodeClimate with appropriate settings