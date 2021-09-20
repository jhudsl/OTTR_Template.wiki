Here's a standard workflow for adding new content to your course. If you are new to git, its recommended you go through [Happy Git and GitHub for the useR](https://happygitwithr.com/). This is not meant to be a complete guide to git but just a summary of the steps you would need to take to add changes to a course. 

Also if you do not do so already, it's recommended you use a git client to help you manage your branches more easily. [GitKraken](https://www.gitkraken.com/) is one such git client that is handy for this. 

## Starting up a new set of changes
1. [Git clone](https://git-scm.com/docs/git-clone) the repo you are working on. 
2. In Terminal/Command Prompt change your directory to be that git repository directory on your computer
`git checkout -b “name-of-new-branch”`.
3. Start up the Docker image:
`docker run -it -v $PWD:/home/rstudio -e PASSWORD=CHOOSE_PASSWORD -p 8787:8787 jhudsl/course_template`
4. Navigate to `localhost:8787` on  your browser (your username is Rstudio and password is whatever you set it to be in the previous step).

## Editing content 
5. In the RStudio window you just opened, copy the `02-chapter_of_course.Rmd` course and use that as a guide to add a new chapter. 
6. Make your edits. 
7. As you’ve made enough edits and want to save them run `git add filepath`.
8. Now git commit -m “Add a pertinent message here” to add your edits to your branch. 
9. When you are ready to push changes to be online, run git push. 
10. Repeat 6-10 as needed until you are happy with your changes and think they are ready for review. Keep in mind incremental changes can sometimes be a better strategy. 

## Filing a PR
11. Now go to your GitHub repository’s website and click on `Pull Requests`.
12. If you pushed your changes recently you will see a prompt to create a pull request as a yellow banner. Click `Create Pull Request`. 
13. The pull request will be autopopulated with the template -- fill out the pull request prompts and check off the checklist marks by placing an `x` between the brackets of the items you have completed. 
14. Look at the `files changed` tab. Does it show the changes you expected? If not, then continue to make edits following steps 6 - 10 as needed. 
15. When you think it is ready for review, click on `Reviewer` on the right side and choose an appropriate person to review your changes. 

## Merging your PR
16. When you receive feedback, repeat steps 6 - 10 to make edits and incorporate the feedback, all the while communicating with your reviewer through comments on the pull request. 
17. If any of the checks have failed, click on `Details` and try to investigate why.
18. If the checks have passed, and the reviewer thinks it's ready, use the down arrow next to the `merge` button to choose `squash and merge`. 