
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

Now, you can go through each of the other files listed in the checklist and make sure that the existing Rmd template files are changed to fit your course. Dont worry about adding the bulk of your content yet, you can do that later after you learn more about setting up your course, but this checklist will help you get started.

There are `{}` in these files to get you started filling out information and should be deleted after you've filled them out. 

**Remember make your changes in a new branch to enable you to make pull requests with Git.** This will later be very important for the automated tasks that are part of the template. If you are unfamiliar with how to do a pull request, please see the [previous section](https://github.com/jhudsl/DaSL_Course_Template_Bookdown/wiki/Start-a-new-course) about how to do this.


It is likely that you might see something like this with your pull requests which will happen if you have too many new words not in the dictionary:

![Spelling check fails](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/screenshots/spell_check_fails.png)

We will discuss how to get the spelling results and fix your file in a bit, but for now you can press the merge pull request button.


Once this is done, you can start on the next issue guide checklist called `New Course - Set Repository Settings`. We will explain how with the [next section](https://github.com/jhudsl/DaSL_Course_Template_Bookdown/wiki/Setting-up-your-repository-settings).

