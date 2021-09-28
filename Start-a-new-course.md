## Use our template 
1. In the upper right of the landing page for this repository, click the green `Use this template` button and follow the steps to set up your course's GitHub repository.

![Where is the `Use this template` button?](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/template_button.png)

2. Name your repository fill in a short description (If this is an ITCR course, start the repo name with `ITCR_`).

![Creating new course repository](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/creating_new_course_repo.png)

Now if you go to `Issues` you will see issues filed that you can follow to set up the new course! Note that this may require you to wait a minute and refresh the page.

![Issues to Guide you through creating the course](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/guides_issues.png)


3. Clone the repository

We then recommend that you set up a project with RStudio and connect this with your repository on GitHub.

<details> <summary> Click here to see more about creating new projects in RStudio and setting them up with Git version control. </summary>

First, to create a new project in RStudio, select File > New Project.
![Make a new project](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/new_project.png)

Select a directory for your course to live. We suggest a new directory.

![Select a directory for your new project](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/select_directory.png)

Select `New Project` for project type.

![Select project type](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/project_type.png)

If creating a new directory for your project, name the new directory and decide where it should be.

![New Project Directory](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/project_directory.png)


Go back to your new GitHub repository for the course you are creating and click on the green button on the right corner of the landing page to clone the repository.

This will pop up a window that looks like this:

![Clone the GitHub repo to work on the files on your local machine](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/clone.png)

Click the button that looks like a clip board to copy the location of your repository on GitHub.

In the terminal pane of RStudio, make sure you are in the newly created directory for your project.

Then type: `git init` and press enter.

Then type:`git clone` and paste the location of the repository that you just copied from GitHub and press enter.

Finally type: `git pull origin main` and you should see the files on GitHub populate your directory.

This will give you a message like this:

![cloning messages](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/messages.png)

Next make a new git branch in the terminal in RStudio by typing the following and replacing `branch_name` with something that makes sense for you like `update_about`: `git checkout -b branch_name`

Now you are ready to start making changes to files for the next section!

</details>