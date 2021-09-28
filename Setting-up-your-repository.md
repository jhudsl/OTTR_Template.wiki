
Now if you go to the `Issues` on GitHub for your course you will see issues filed that you can follow to set up the new course! Note that this may require you to wait a minute and refresh the page.

![Issues to Guide you through creating the course](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/guides_issues.png)


## Setting up the repository

1. Start with the issue called `New Course - Templates to Edit`.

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

If you are new to git... recall that now you need to push your changes like so:

`git commit -m "first changes"`

`git push`

This will likely tell you a message if you are doing this in a branch other than main (which we highly suggest you do so that you can make a pull request also called PR). Copy and paste what git tells you to do. Make sure you erase anything that gets added when you attempt to copy and paste and hit enter!

Delete the `code_output` folder if you do not expect to have any code output (or rename it if you wish to call the folder something else).

Now, you can go through each file (the issues have checklists to guide you) and make sure the existing Rmd template files are changed to fit your course.

There are `{}` in these files to get you started filling out information and should be deleted after you've filled them out. **Make your changes in a new branch to enable you to make a pull request with Git.** If you are unfamiliar with how to do this, please see the previous section about how to set up a RStudio project with Git/GitHub.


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