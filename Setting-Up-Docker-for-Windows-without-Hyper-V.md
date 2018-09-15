1. Download [Docker Toolbox](https://docs.docker.com/toolbox)
2. Download [Virtual Box](https://www.virtualbox.org/wiki/Downloads)
3. Open **Docker Quickstart Terminal**
4. Wait for it to finish installing the image
   After it has finished you should see this image
   ![](https://github.com/clydeu/docker/blob/master/ScreenShots/DockerQuickStartTerminal.png)
5. Right click on your PC and choose Properties
6. Choose **Advanced System Settings**
7. Go to **Advanced tab** and click **Environment Variables**
8. You should see the following variables added:
   ![](https://github.com/clydeu/docker/blob/master/ScreenShots/EnvironmentVariables.png)
9. Test your configuration by running `docker run hello-world`
   ![](https://github.com/clydeu/docker/blob/master/ScreenShots/DockerTest.png)
10. Now check to see the hello-world image by running `docker images`
   ![](https://github.com/clydeu/docker/blob/master/ScreenShots/DockerImages.png)