# 1. Introduction and Purpose
* ## Project: 
Install Simple PhotoSite in Ruby on Rails using SQLite database ONTO an Amazon EC2 instance via Docker
* ## YouTube URL: [https://youtu.be/U7fNN9bCles](https://youtu.be/U7fNN9bCles)
* ## Docker: 
I have installed docker via Docker Hub, first I deploy my docker file into Docker Hub after then that from command prompt I have logged in to my docker hub to pull that docker file into my AWS instance.

***
# 2. Demonstration of Application Working

## AWS Homescreen
<img src="https://github.com/dikshantjn/PS5/blob/master/1.png"></img>

## EC2 Instance
<img src="https://github.com/dikshantjn/PS5/blob/master/2.png"></img>

## Security Group
<img src="https://github.com/dikshantjn/PS5/blob/master/3.png"></img>

## Connect to Ubuntu Server in AWS
<img src="https://github.com/dikshantjn/PS5/blob/master/4.png"></img>
## Docker Login
<img src="https://github.com/dikshantjn/PS5/blob/master/5.png"></img>

***
# 3. Issues
### In this project we tried to use dockerhub to make docker containers for images and use them on amazon ec2 ubuntu server.

### 1. while using the command "docker build ." we get an error : "Directory name should be in lowercase"

### 2. However after installing all files such as ruby, rails and sqlite on the ubuntu serve, while trying to run the "docker-compose.yml" file we encountered an error saying: "ERROR: The Compose file '.\docker-compose.yml' is invalid because: ###services.web.build contains an invalid type, it should be a string, or an object"
### Thus we were not able to complete the full project.

***
# 4. Youtube-URL

AWS SETUP : [https://youtu.be/U7fNN9bCles](https://youtu.be/U7fNN9bCles)
***
# 5. Special Issue 1 (What happens when instances stop working ?)
<br> After the instances stop working, what happens to the data on any ephemeral store volumes? Data is automatically saved in an EBS volume. Data is unavailable until the instance is restarted. Data will be deleted and will no longer be accessible. Any bug-fixes can be done at this time. The only charge which taken is for the storage costs.

***
# 6. Special Issue 2 (What happens when you reboot a instance and what can you do?)
<br> An instance reboot is equivalent to an operating system reboot. In most cases, it takes only a few minutes to reboot your instance. When you reboot an instance, it keeps its public DNS name (IPv4), private IPv4 address, IPv6 address (if applicable), and any data on its instance store volumes.
<br> We can create rules to schedule reboots of our instances.
