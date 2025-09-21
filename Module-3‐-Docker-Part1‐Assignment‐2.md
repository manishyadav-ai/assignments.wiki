**Problem Statement**

* 1. Save the image created in assignment 1 as a Docker image 
* 2. Launch container from this new image and map the port to 81 
* 3. Go inside the container and start the Apache2 service 
* 4. Check if you are able to access it on the browser

**Solution**

* Step 1: Commit the running container as an image
* Assume your container name is apache-container (from last step).
  * docker commit apache-container ubuntu-apache:v1

* This creates a new image called ubuntu-apache:v1.

* Check:
  * docker images

* Step 2: Launch new container from saved image on port 81
  * docker run -it -d -p 81:80 --name apache81 ubuntu-apache:v1
  * This maps EC2:81 → Container:80.
  * Container is running in background.

* Step 3: Go inside the new container and start Apache2
  * docker exec -it apache81 bash

* Inside container:
* service apache2 start

*  Step 4: Test in Browser
* Get EC2 Public IP (say X.X.X.X).
* Open in browser:
* http://X.X.X.X:81

<img width="2249" height="1018" alt="image" src="https://github.com/user-attachments/assets/7f7393ae-da44-43e4-ad75-e42b9b6a94aa" />



