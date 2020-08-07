# Migration

## Q&A:

#### Q: Why?
LAD had become too complex to easily maintain, cramming too much into one single script and LAD itself has been archived now in favor of new scripts.

#### Q: What is replacing it?
- For audio: https://github.com/RandomNinjaAtk/docker-amd
- For video: https://github.com/RandomNinjaAtk/docker-amvd

#### Q: What about Lidarr?
You can migrate your Lidarr container to Linuxserver.io lidarr:preview (https://github.com/linuxserver/docker-lidarr)
The base image for this container is the one mention above. You can simply change the image to this one, you will now have a Lidarr only container. To perform some cleanup, you should delete the following folder `/config/scripts` and finally remove the ENV settings that are not used by the new container.