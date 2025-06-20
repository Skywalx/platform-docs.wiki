# Onboarding onto the platform

To deploy your gamemode onto our platform, create a fork of our [platform-product-base](https://github.com/Skywalx/platform-product-base) repo on your personal or company profile and make sure it is private.
This repo contains the base server files, including all the necessary config and plugins baked into your docker image, in order to run on the skywalx platform.

Our convention is calling the repo "product-yourgamemode-name".
The fork will start out public, as GitHub does not allow for changing the visibility of a fork. 
Now go to the settings page of your newly created fork, and click "leave the network" and confirm. 
Once done, you will be able to change the visiblity of your fork to private. This makes sure that your plugins are not publicly accessible once you start to check them into the fork repo. 