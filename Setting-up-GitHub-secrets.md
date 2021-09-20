The Github actions that this repository uses needs four Github secrets set up if you are not a part of the `jhudsl` organization.

It's important that these are set up and named exactly what they are below in order for Github actions to work correctly.

See [Github Actions section](#github-actions) for how you can customize Github actions which can change the necessity of these secrets.  

![Github secrets](https://raw.githubusercontent.com/jhudsl/DaSL_Course_Template_Bookdown/main/resources/git-secrets.png)

To set up these repository secrets, on your repository's main Github page, go to `Settings` and scroll down to see `Secrets` on the left side menu bar.

For each new secret, click the `New repository secret` button and set each as follows, clicking `Add secret` as you fill each in appropriately:  

_Name: `GH_PAT`_:  
*If you are a part of `jhudsl` organization you do not need to set these.
For `value`: Create a personal access token [following these instructions](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token#creating-a-token). Underneath `Select scopes`, check both `repo` and `workflow`.
Then copy the PAT and save as the value.

## Dockerhub related secrets

Note these are not required if [Docker update Github actions are not turned on](#about-customizing-render-bookdownyml-also-called-build-all).
*If you are a part of `jhudsl` organization you do not need to set these.

_Name: `DOCKERHUB_USERNAME`_:  
For `value`: put your login username for https://hub.docker.com/

_Name: `DOCKERHUB_TOKEN`_:   
For `value`: put a access token for Dockerhub.
You can create this by following [these instructions](https://docs.docker.com/docker-hub/access-tokens/#create-an-access-token).

## Google Slide related secrets

Note these steps are not required if [Google slide update Github actions are not turned on](#about-customizing-render-bookdownyml-also-called-build-all).

Before following these steps, you'll need to set up the Google slides following the [instructions here](#adding-images-and-graphics).

To set up Google Slides Github Actions, you'll need to do some set up, but you will only have to do this once.

You'll need three secrets and you'll need to run some steps in your local R/RStudio _outside of Docker_ to get some of them.

Install the package, `rgoogleslides` if you have not before.
```
install.packages("rgoogleslides")
```
Then, run the following:
It will open up a browser and ask you to sign in
```
token <- rgoogleslides::authorize()
```

There are two tokens you'll need, an `ACCESS` token and a `REFRESH` token.
Once you've run the above steps you can get these tokens by running for the `ACCESS` token:
```
token$credentials$access_token
```
and for the `REFRESH` token:
```
token$credentials$refresh_token
```

Now to set up these as Github secrets, on your repository's main Github page, go to `Settings` and scroll down to see `Secrets` on the left side menu bar.
Click the `New repository secret` button and set each as follows, clicking `Add secret` as you fill each in appropriately:  

_Name: `GOOGLE_SLIDE_ACCESS_TOKEN`_:  
For `value`: paste the output from `token$credentials$access_token` from the steps above.

_Name: `GOOGLE_SLIDE_REFRESH_TOKEN`_:  
For `value`: paste the output from `token$credentials$access_token` from the steps above.

Lastly, set your Google Slide ID:

_Name: `GOOGLE_SLIDE_ID`_:  
For `value`: set the presentation ID of your main Google Slides for this course.
Set up the Google slides following the [instructions here](#adding-images-and-graphics).
The [<presentationID> is in the URL](https://developers.google.com/slides/how-tos/overview#the_structure_of_a_presentation) of your Google Slide:
```
https://docs.google.com/presentation/d/<presentationId>/edit
```

Once you click `Save` for all of these, you should be all set.
