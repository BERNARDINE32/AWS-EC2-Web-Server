  Launch a Web server on AWS EC2

## Overview
  This project walks through lauching a virtual web server on Amazon EC2, connecting to it securely through a browser -based shell, and serving a simple web page with Apache. 


## Services and tools used 
  - Amazon EC2 (Amazon Linux 2025 , t2.micro)
  - EC2 Instance Connect 
  - Security Groups
  - Apache HTTP server (httpd)
  

  ## steps to Launch a web sever om AWS EC2
  1.launched an Ec2 instance with a secuirty group allowing SSh (22) and HTTP (80)
  2.Connected using EC2 instance connect in the browser
  3. Installed and started Apache with dnf and systemcl
  4. Created an index.html page in var/www/html


  5. verified the page by visisting the instance public IP address.

  ## What I Learned
  - How EC2 instances and security groups work
  - Connecting securely without managing SSH keys
  - Installing and managing services on Linux
