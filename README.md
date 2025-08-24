# Deploying My First Website (Snapchat Clone)
_______________________________________________
### Introduction
 This project represent my  first experiance in deploying a website. I created and hosted a simple Instagram-
 like static website consisting of a homapage and login page. The main objective of project was to learn -
 how to deploy a website on a cloud server using nginx and make it accessible over the internet via a public
 IP address.
 __________________________________________________________________________________________________________________


### Features

   ▪ Homepage with Instagram-Style logo and welcome
  
   
   ▪ Login page with:

     🔘 Username / Email input
   
     🔘 Password input

     🔘 "Forgot Password" link 

     🔘 "Sign Up" option for users

   ▪ Hosted on a public IP for external access.
____________________________________________________________________________________________________________________

### Prerequisites

Before deploying this project, ensure you have:


  ▪ A Amazon Linux Server (AWS).
  
  ▪ Apache2 or nginx web server installed.

  ▪ Basic knowledge of.

         🔘 HTML & CSS

         🔘 Linux Commands

  ▪ A web browser to verify deployment.      

____________________________________________________________________________________________________________________



Step 1:Launch Instance 

<img width="1753" height="855" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/555e0e07-755a-4220-b4ad-6596095ee78e" />

Step 2:Connect to the ec2 instance using SSH key

1.copy the SSH command

<img width="1753" height="867" alt="Screenshot (27)" src="https://github.com/user-attachments/assets/7be846c6-d298-4610-9c43-dd3e983da11f" />


2. go to SSH key folder and open Git Bash and paste command.

<img width="1743" height="869" alt="Screenshot (30)" src="https://github.com/user-attachments/assets/ea494b8a-2c06-48be-be1f-e6b52840235e" />



step 3:Install the nginx Web server

  
command: sudo apt update  
<img width="1368" height="454" alt="Screenshot (15)" src="https://github.com/user-attachments/assets/0c0b104e-000b-4792-b9d7-a82bcf3d5e4f" />

2. Install the nginx Web Server



  
<img width="1760" height="939" alt="Screenshot (16)" src="https://github.com/user-attachments/assets/a8500e6e-b061-4e77-b370-fb0dbc4b19f5" />

Step 4:Start Enable and Check Status on every system boot.



1.Start the nginx service immediately.


2.Enables nginx to automatically start and every system boot


3.Check status of the web server



commands.


1.sudo systemctl start nginx 

2.sudo systemctl enable nginx

3.sudo systemctl status nginx



<img width="1757" height="892" alt="Screenshot (17)" src="https://github.com/user-attachments/assets/eefa7363-f82c-416a-a926-fdaf9810ff54" />





Step 5:Go to the default Directory (cd /usr/share/nginx/html/)

<img width="1760" height="307" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/11e251c1-03eb-4b2d-9930-d9f37f98afb3" />



Step 6:Create a Directory (instagram) and go inside that directory



<img width="1584" height="374" alt="Screenshot (19)" src="https://github.com/user-attachments/assets/111d6a07-b100-4a91-80d5-a6e6cdb9241d" />


Step 7:Download the image to be insert in the website

   1. image daownloaded for index page


<img width="1760" height="886" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/798ddd51-d6b5-40de-be0b-73c47f41abf4" />

 

Step 8: Create a index.html page


 1.create the index.html
 


   comamnd:  sudo vim index.html



  <img width="1584" height="195" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/1e8a50b6-55ad-4401-8fff-26782dc5dbc5" />



  2.Insert code in index.html





  
  <img width="1584" height="270" alt="Screenshot (21)" src="https://github.com/user-attachments/assets/191e4491-1675-48f9-8df3-beb23e4956dc" />





  Step 9: Create a login.html page



   1.Create the login.html


   command. sudo vim login.html



<img width="1073" height="180" alt="Screenshot (31)" src="https://github.com/user-attachments/assets/65c81b8e-6c29-4c47-b373-7471d20b03f4" />



   2.insert code in login.html



<img width="949" height="329" alt="Screenshot (25)" src="https://github.com/user-attachments/assets/72ed8ca0-911e-400f-9c91-11d6c7998bac" />




Step 10 : Congfiguring nginx Root Directory


    1.Go To the nginx.conf




<img width="1203" height="174" alt="Screenshot (32)" src="https://github.com/user-attachments/assets/b630c01c-792b-43bb-b4d5-85ea1bd69241" />


   2.Find the server block change the root directory and restart nginx



  <img width="1643" height="969" alt="Screenshot (33)" src="https://github.com/user-attachments/assets/eb6a1a73-08bb-4cf6-b9fd-e4e7c0f0fb04" />




 Step 11:Copy public IP Address paste to any browser



<img width="951" height="861" alt="Screenshot (28)" src="https://github.com/user-attachments/assets/cb44b67c-c200-48d5-9320-d38f220c8587" />





<img width="754" height="859" alt="Screenshot (24)" src="https://github.com/user-attachments/assets/66fbf15c-603c-4672-8c62-7fca21fc94d5" />


### summary 


    This Project demonstrates the deployment of a static website on an amazon linux ec2 instance using nginx. it
    involves launching an ec2 instance, installing and confuguring the web browser,uploading the wwebsitefiles,and
    accessing the site through its public IP address.
    
