

**Solution**

* Step 1: Create a sample HTML file
* Create a file called index.html in the same directory as your Dockerfile:

<img width="984" height="518" alt="image" src="https://github.com/user-attachments/assets/1b151745-24bf-4fa0-bf2b-a72a790284a4" />

* Step 2: Update your Dockerfile

* Here’s the new Dockerfile (building on the last one):

<img width="920" height="944" alt="image" src="https://github.com/user-attachments/assets/fc66420e-1fc6-4c93-afe0-8c0469464171" />

* Step 3: Build the image
  * docker build -t ubuntu-apache-custom:v1 .

* Step 4: Run the container
  * docker run -d -p 80:80 --name apache-custom ubuntu-apache-custom:v1

* Step 5: Verify
* On the EC2 host:
  * curl http://localhost

* Should return your custom HTML.
* In the browser:
* http://<EC2_PUBLIC_IP>

* Should show “Welcome to My Custom Apache Page!” 🎉