1) make a git repo.

2) Clone the repo to a folder

git clone https://github.com/your-username/your-repository.git

3)To add hidden files while coping

shopt -s dotglob

4)cp -r /path/to/your/ros/package/* /path/to/cloned/repository/

5)cd /path/to/cloned/repository/

### 6)Add the changes:

git add .

###  7) Commit the changes:

git commit -m "Initial commit"

###   8) Push to GitHub:

git push origin master

9) Would need to create token insted of password

