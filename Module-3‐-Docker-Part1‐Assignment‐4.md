**Problem Statement**

* Create a Dockerfile with the following specs: 
  * Ubuntu container 
  * Apache2 installed 
  * Apache2 should automatically run once the container starts

**Solution**

* Dockerfile
  * <# Base image>
  * FROM ubuntu:20.04

  * <# Prevent interactive prompts during package install>
  * ENV DEBIAN_FRONTEND=noninteractive

  * <# Update and install Apache2>
  * RUN apt-get update && \
    * apt-get install -y apache2 && \
    * apt-get clean && \
    * rm -rf /var/lib/apt/lists/*

  * <# Expose Apache default port>
  * EXPOSE 80

  * <# Start Apache in foreground (so container keeps running)>
  * CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]

*  Build the image
   * docker build -t ubuntu-apache-autostart:v1 .

* Run the container
  * docker run -d -p 80:80 --name apache-auto ubuntu-apache-autostart:v1

* Verify
*From EC2 host:
  * curl http://localhost

* Should return the Apache2 default page HTML.
* From browser:
  * http://<EC2_PUBLIC_IP>