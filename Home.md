# Frickl Wiki

Frickl contains of two parts: the [server side](https://github.com/sebastian-raubach/frickl-web-server) which handles the database, image import and API and the client side part (this repository) which puts a nice web-interface on top of the API.

## Requirements

There are two different options when it comes to running Frickl yourself.

1. Use the Docker image.
2. Build and run Frickl manually.

### Docker Image
Option 1 requires the least amount of configuration and it's the option I would recommend. I actually run the Docker image of Frickl on a Raspberry Pi 4 myself. All you need is a machine that has [Docker](https://www.docker.com/) installed. Most Linux distributions will have this available in their software sources. There are detailed installation instructions available on the [Docker website](https://docs.docker.com/install/) for Linux, Windows and MacOS.

For instructions on how to use the Docker image and making the setup even easier using docker-compose, please check out the [dedicated GitHub repository](https://github.com/sebastian-raubach/frickl-docker).

### Build and run
Option 2 is for people who either can't or won't use Docker or who already have MySQL and Tomcat running on a machine anyway.

TODO: More