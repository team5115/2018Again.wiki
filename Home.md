# How to merge things

`git remote add upstream https://github/com/frc-team5115/2018Again.git`

`git fetch upstream`

if you aren't already on your personal branch 

`git merge upstream/master`

if you have conflicts, git will automatically populate the conflicting files with markers indicating what needs to be merged

`git add .`

`git commit -m "something something fixed merge conflicts"`

`git push origin master`

once you've fixed conflicts it should not only sync your repository to the master but also let you merge your newly added code to the master repo, its like killing two birds with five different stones.
