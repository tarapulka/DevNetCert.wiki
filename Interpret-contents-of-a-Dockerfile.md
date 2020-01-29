Dockerfile is a step-by-step instructions for building a Docker image.

**FROM:** This instruction is used to define the base image for our image.

**COPY** and **ADD**: These are used to copy one or more local files into an image. The Add instruction supports an extra two functionalities, to refer to a URL and to extract compressed files.

**RUN** and **CMD**: This instruction takes a command as a parameter that will be executed during the construction of the image. The Run instruction creates a layer so that it can be cached and versioned. The CMD instruction defines a default command to be executed during the call to run the image. The CMD instruction can be overwritten at runtime with an extra parameter provided.

**ENV**: Allows you to instantiate environment variables that can be used to build an image. These environment variables will persist throughout the life of the container.

**WORKDIR**: This instruction gives the execution directory of the container.

https://docs.docker.com/engine/reference/builder/