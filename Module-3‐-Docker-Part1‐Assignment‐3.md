**Problem Statement**

* 1. Use the saved image in the previous assignment 
* 2. Upload this image on Docker Hub 
* 3. On a separate machine pull this Docker Hub image and launch it on port 80 
* 4. Start the Apache2 service 
* 5. Verify if you are able to see the Apache2 service

**Solution**

* Step 1: Use the saved image
* You already have ubuntu-apache:v1 from the previous assignment. Verify:
  * docker images

* Step 2: Upload this image to Docker Hub
* Login to Docker Hub (on EC2 host):
  * docker login
* Enter your Docker Hub username and password / PAT.
* Tag the image with your Docker Hub username:
  * docker tag ubuntu-apache:v1 <your-dockerhub-username>/ubuntu-apache:v1
* Push the image:
  * docker push <your-dockerhub-username>/ubuntu-apache:v1
* Now your image is available on Docker Hub.

* Step 3: On a separate machine, pull the image
* On another EC2 instance (or even your laptop with Docker installed):
  * docker pull <your-dockerhub-username>/ubuntu-apache:v1
* Launch it, mapping container port 80 to host port 80:
  * docker run -it -d -p 80:80 --name apache80 <your-dockerhub-username>/ubuntu-apache:v1

* Step 4: Start Apache2 service
* Enter the container:
  * docker exec -it apache80 bash
* Then inside:
  * service apache2 start

* Step 5: Verify in browser
* From the second machine’s host (EC2 or local):
 * curl http://localhost

<img width="2235" height="567" alt="image" src="https://github.com/user-attachments/assets/0f868a95-dcdc-4fc4-9717-c75cf11930ce" />

<img width="2246" height="648" alt="image" src="https://github.com/user-attachments/assets/4bc9a4b3-0d99-40ce-b42f-b0ac1c59d142" />
