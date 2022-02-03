
The OTTR robots need permissions to run some of the actions. You only need to do this once as an organization (if this course is under `jhudsl` you don't need to do this step). 

To give them permission for all the actions, you need to set a GitHub secret. Go to `Settings` > `Secrets` and scroll down to `organization secrets` or you can set this for each repository by creating a repository secret. To set up these repository secrets, on your repository's main GitHub page, go to `Settings` and scroll down to see `Secrets` on the left side menu bar.

If you you are creating multiple courses underneath the same GitHub organization, you will only need to do this once if you set it as an `Organization secret` -- scroll to the bottom of the secrets page. Alternatively, you will need to do this for each repository and set a `Repository secret`. For each new secret, click the `New secret` button and set each as follows, clicking `Add secret` as you fill each in appropriately:  

### Github token
*If you are a part of `jhudsl` organization you do not need to set this.

_Name: `GH_PAT`_:  
For `value`: Create a personal access token [following these instructions](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token#creating-a-token). Underneath `Select scopes`, check both `repo` and `workflow`.
Then copy the PAT and save as the value.

### Dockerhub related secrets

* Note these are not required if Docker update GitHub actions are not turned on.
* [Read these instructions about how to set up a Docker image for your repository](#about-customizing-render-bookdownyml-also-called-build-all).
* If you are a part of `jhudsl` organization or do not need a customized Docker image to render your content then you do not need to worry about setting these.
* These secrets must be set to Dockerhub login information for an account that has write access to the image you are using for the repository. 

_Name: `DOCKERHUB_USERNAME`_:  
For `value`: put your login username for https://hub.docker.com/ 

_Name: `DOCKERHUB_TOKEN`_:   
For `value`: put a access token for Dockerhub.
You can create this by following [these instructions](https://docs.docker.com/docker-hub/access-tokens/#create-an-access-token).


See [GitHub Actions section](https://github.com/jhudsl/OTTR_Template/wiki/How-to-set-up-and-customize-GitHub-actions-robots) for how you can customize Github actions depending on the needs of the course you are working on.