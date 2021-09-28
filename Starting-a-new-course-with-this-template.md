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

Start with the issue called `New Course - Templates to Edit`.

![Templates to Edit Guide Checklist](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/templates_to_edit.png)

_If you are creating an ITCR course:_

- Use git to delete `_output.yml` and `index.Rmd` files like so:
    `git rm _output.yml` and `git rm index.Rmd`
    This will remove these files locally and on GitHub.
- Keep the `_output-itcr.yml` and `index-itcr.Rmd` files but use git to rename them to remove the `-itcr` parts of those file names like so:
    `git mv _output-itcr.yml _output.yml` and `git mv index-itcr.Rmd index.Rmd`

_If you are creating any other courses:_

- Use Git to delete the `_output-itcr.yml` and `index-itcr.Rmd` files like so:
    `git rm _output-itcr.yml` and `git rm index-itcr.Rmd`

Now you just need to push your changes like so:
`git commit -m "first changes"`

`git push`

This will likely tell you a message. Copy and paste what git tells you to do. Make sure you erase anything that gets added when you attempt to copy and paste and hit enter!


Now, you can go through each file (the issues have checklists to guide you) and make sure the existing Rmd template files are changed to fit your course, and delete the `code_output` folder if you do not expect to have any code output (or if you wish to call the folder something else).
There are `{}` in these files to get you started filling out information and should be deleted after you've filled them out. **Make your changes in a new branch to enable you to make a pull request with Git.** If you are unfamiliar with how to do this, please see the above section about how to set up a RStudio project with Git/GitHub.

<details> <summary>Also see here for more information about how to make changes to your files with pull requests using RStudio and Git.</summary>

To make changes to files, you can open them in Rstudio by clicking on the file name from the file pane (lower right corner).

![Open File in RStudio](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/file_pane.png)

After editing a file, make sure you save it.

Then in the terminal you can use Git for version control. Again, if you are new to Git please see this [tutorial](https://happygitwithr.com/).

However, as a brief introduction:

You can type: `git add` and the file name to stage it for committing to GitHub. For example `git add about.Rmd`.

Then type a message about what changes you are committing to the copy on GitHub:

For example:

`git commit -m "updating the about file."`

Then type `git push`.

You will get a message about your branch the first time - you can do what git suggests. Then on GitHub you should see that new Pull Request is possible.

Click on the green button that says `Compare & pull request`.

![New pull request possible](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/pull_request.png)

Then fill out the prompt with the information about your pull request. Don't worry if some of the later sections are unclear, we will get to more of that in a bit.

![Submitting pull request](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/pull_request_2.png)

When you are done click the `Create pull request` button!

The first time you shouldn't have any conflicts with the main branch, thus you should see something like this:

![Pull request output](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/pull_request_3.png)

If everything looks good, you can press the `Merge pull request` button.
</details>


It is likely that you might see something like this with your pull requests which will happen if you have too many new words not in the dictionary:

![Spelling check fails](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/spell_check_fails.png)

We will discuss how to get the spelling results and fix your file in a bit, but for now you can press the merge pull request button.


Once this is done, you can start on the next issue guide checklist called `New Course - Set Repository Settings`.

## Recommended repository settings:

With your course repository set up, there are some settings recommended for development.

Using the issue guide checklist called `New Course - Set Repository Settings`, you can walk through the steps for setting up your repository as we would recommend.

![Next issues checklist for repository settings](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/guides_issues_2.png)

## Set up GitHub pages

Go to `Settings` > `Pages`.

![Find pages settings](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/pages_settings.png)

![Change pages settings](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/change_pages_settings.png)

- Under `Source`, pick the drop down menu and pick `main` and `/docs`.  
- Then click `Save`.  
- Lastly, check the box that says `Enforce HTTPS` at the bottom of this page.   

![Enforce HTTPS](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/change_https.png)

## Set up branches

Go to `Settings` > `Branches` and click `Add rule`.

![Add branch rule](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/branches.png)

For `Branch name pattern`, put `main`.

![Put main for branch name pattern](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/main.png)

_Protect the main branch_:  
Then check the box that says `Require pull request reviews before merging`.

_Make sure branches are updated_:  
- Check the box that says `Require status checks to pass before merging`.
- Underneath this also check the box that says `Require branches to be up to date before merging`.

![Branch settings](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/branch_settings.png)

Submit a pull request if you haven't already done so, to enable you to do the next step of establishing the branch settings.

_Use automatic spell and URL checks_:  
After the first pull request, a couple of checks will automatically happen and then appear here in settings.
Then, you can require these checks to pass before merging pull requests by returning here and selecting them - they are `url_check` and `style-n-check` they will check that the urls work and that the code is styled using the `stylr` package and that the spelling is correct using the spelling package respectively.
See the [Github Actions page](https://github.com/jhudsl/DaSL_Course_Template_Bookdown/wiki/How-to-set-up-and-customize-GitHub-actions-robots) for more details on these.

After setting up these new branch items, click `Create` and `Save changes`.

If you are a part of JHU DaSL then you can skip the next section and start thinking about what content you will add.

Otherwise, you will need to do the [next section](https://github.com/jhudsl/DaSL_Course_Template_Bookdown/wiki/Setting-up-GitHub-secrets) to set up Git Secrets. 