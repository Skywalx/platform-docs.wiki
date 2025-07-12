# Onboarding onto the platform
**Please note this is a temporary working solution, we know this is not an ideal process and are working on improving iteratively.**


## GitHub
To deploy your gamemode onto our platform, create a fork of our [platform-product-base](https://github.com/Skywalx/platform-product-base) repo on your personal or company profile and make sure it is private.
This repo contains the base server files, including all the necessary config and plugins baked into your docker image (basically creating a fat image), in order to run on the skywalx platform.

Our convention is calling the repo "product-yourgamemode-name".
The fork will start out public, as GitHub does not allow for changing the visibility of a fork. 
Now go to the settings page of your newly created fork, and click "leave the network" and confirm. 
Once done, you will be able to change the visiblity of your fork to private. This makes sure that your plugins are not publicly accessible once you start to check them into the fork repo. 

## Setting up your image
Clone your fork, go into the server folder. In there the same structure holds as a normal purpur server. 
Now drop your plugin jars including their configs into the plugins folder. 
This will bake them into the docker image. 
Change any of the server settings to accommodate your gamemode needs.

## Building your image
Make sure you have docker desktop installed, if not check [how to install docker desktop](https://docs.docker.com/desktop/) or any other installation method yourself. 
Once installed open a terminal and head into the fork directory and build your docker image using `docker build --no-cache -t <your-repo-name> ./server` and after run `docker save <your-repo-name> -o <your-repo-name>.tar`. 
Now transfer the tar file to a platform operator (contact through [Discord](https://discord.skywalx.com/) for further instructions).
We will verify and upload your image onto the network.