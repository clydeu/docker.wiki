### Explore docker image contents

`docker run -it <image name> sh`

**For images with an entry point:**

`docker run -it --entrypoint sh <image name>`

### Docker image build history (steps)

`docker image history --no-trunc <image name> > image_history`