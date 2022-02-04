<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Add jhudsl-robot as a collaborator](#add-jhudsl-robot-as-a-collaborator)
- [Set up your Github Personal access token](#set-up-your-github-personal-access-token)
- [Recommended repository settings](#recommended-repository-settings)
  - [Set up GitHub pages](#set-up-github-pages)
  - [Set up branches](#set-up-branches)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Add jhudsl-robot as a collaborator
\*You can skip this step if your course is in the `jhudsl` organization.

The [Github actions](https://github.com/jhudsl/OTTR_Template/wiki/How-to-set-up-and-customize-GitHub-actions-robots) in this repository need permissions to fully function.
To this end, you need to add the `jhudsl-robot` as a collaborator on your repository with write permissions.

In your repository, go to your `Settings` > `Collaborators & Teams` and click on `Add people`.
In the pop up window, search for and add `jhudsl-robot`.

<img src="https://github.com/jhudsl/OTTR_Template/raw/main/resources/screenshots/add-jhudsl-robot.png" width = 400>

Choose the `write` option then click `Add jhudsl-robot to this repository`.

## Set up your Github Personal access token

The OTTR robots need permissions to run some of the actions. You only need to do this once as an organization (if this course is under `jhudsl` you don't need to do this step).

To give them permission for all the actions, you need to set a GitHub secret. Go to `Settings` > `Secrets` and scroll down to `organization secrets` or you can set this for each repository by creating a repository secret.

- Click `New repository secret` button.
- Under name you must use `GH_PAT`.
- For `value`: Create a personal access token [following these instructions](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token#creating-a-token). Underneath `Select scopes`, check both `repo` and `workflow`.
Then copy the PAT and save as the value. Your Github actions should all be able to run smoothly now.

## Recommended repository settings

With your course repository set up, there are some settings recommended for development.

Using the issue guide checklist called `New Course - Set Repository Settings`, you can walk through the steps for setting up your repository as we would recommend.

![Next issues checklist for repository settings](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/guides_issues_2.png)

### Set up GitHub pages

Go to `Settings` > `Pages`.

![Find pages settings](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/pages_settings.png)

![Change pages settings](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/change_pages_settings.png)

- Under `Source`, pick the drop down menu and pick `main` and `/docs`.  
- Then click `Save`.  
- Lastly, check the box that says `Enforce HTTPS` at the bottom of this page.   

![Enforce HTTPS](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/change_https.png)

### Set up branches

\* Don't set these settings right away! Wait a few minutes after starting your repository.

Go to `Settings` > `Branches` and click `Add rule`. This is only possible if you have GitHub Pro, Team, or Enterprise access. We recommend seeing if your organization can give you access if you do not already have access. To get this access through your organization, you will need to transfer ownership of your repo to your organization. See [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository) about how to do this.

![Add branch rule](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/branches.png)

For `Branch name pattern`, put `main`.

![Put main for branch name pattern](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/main.png)

_Protect the main branch_:  
Then check the box that says `Require pull requests before merging`.

_Make sure branches are updated_:  
- Check the box that says `Require status checks to pass before merging`.
- Underneath this also check the box that says `Require branches to be up to date before merging`.

![Branch settings](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/branch_settings.png)

After setting up these new branch items, click `Create` and `Save changes`.

After you submit a pull request if you haven't already done so, you will see several automatic checks happening. Don't be alarmed if this image looks slightly different as we make updates to the template:

![Automatic updates](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/automatic_checks.png)


These checks will do important things like:
* Check that the all the urls actually take learners somewhere
* Check that the code is styled using the `styler` package
* Check that the spelling is correct using the `spelling` package
* Create previews of the rendered versions of the course
* Check the formatting of any quizzes

Note that these Github actions checks all assume that you are creating pull requests and print out their assessments on the pull request you opened.

See the [Github Actions page](https://github.com/jhudsl/OTTR_Template/wiki/How-to-set-up-and-customize-GitHub-actions-robots) for more details on these.

If you are a part of JHU DaSL then you can skip the next section and the issue about GitHub secrets and start adding more content!

There is one more issue that you can do to get updates for template files.
![one more issue](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/guides_issues_4.png)

We recommend that you do this but it is optional.

![one more issue](https://raw.githubusercontent.com/jhudsl/OTTR_Template/main/resources/screenshots/issue_enroll.png)

See [this section](https://github.com/jhudsl/OTTR_Template/wiki/Receiving-template-updates) to learn more about this or continue following along with the guide which will tell you how to set this up in a bit.

Note that you can comment and close the issues you finish if you click on the issue and scroll down to the comment field to add comments and click the `close issue` button if you are finished.
