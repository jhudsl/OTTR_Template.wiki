Here's a standard workflow for adding new content to your course. 

1. [Git clone](https://git-scm.com/docs/git-clone) the repo you are working on. 
2. In Terminal/Command Prompt change your directory to be that git repository directory on your computer
`git checkout -b “name-of-new-branch”`.

3. Start up Docker image:
`docker run -it -v $PWD:/home/rstudio -e PASSWORD=CHOOSE_PASSWORD -p 8787:8787 jhudsl/course_template`
4. Navigate to `localhost:8787` on  your browser (your username is Rstudio and password is whatever you set it to be in the previous step).

5. Make your edits in the RStudio window you opened with `localhost:8787`. 
6. As you’ve made enough edits and want to save them run `git add filepath`.
7. Now git commit -m “Add a pertinent message here” to add your edits to your branch. 
8. When you are ready to push changes to be online, run git push. 
9. Repeat 6-10 as needed until you are happy with your changes and think they are ready for review. Keep in mind incremental changes can sometimes be a better strategy. 

10. Now go to your GitHub repository’s website and click on `Pull Requests`.
11. If you pushed your changes recently you will see a prompt to create a pull request as a yellow banner. Click `Create Pull Request`. 
12. The pull request will be autopopulated with the template -- fill out the pull request prompts and check off the checklist marks by placing an `x` between the brackets of the items you have completed. 
13. Look at the `files changed` tab. Does it show the changes you expected? If not, then continue to make edits following steps 6 - 10 as needed. 
14. When you think it is ready for review, click on `Reviewer` on the right side and choose an appropriate person to review your changes. 

15. When you receive feedback, repeat steps 6 - 10 to make edits and incorporate the feedback, all the while communicating with your reviewer through comments on the pull request. 
16. 