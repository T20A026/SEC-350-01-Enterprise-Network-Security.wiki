## This is a quick little guide on installing NGINX as a web server on Ubuntu server
- First spin up your Ubuntu server install, configure the static IP you are going to use, and create your user

- Next run ```sudo apt update``` and ```sudo apt install nginx``` to update package list, and install nginx

![image](https://user-images.githubusercontent.com/70958837/222991314-7cd51c60-d1ae-44f5-acc8-f346ae98f3b5.png)

- Now you can edit the index file of the site, and place other pages inside of the site

- The file location is ```/var/www/html/``` and is default named index.nginx-debian.html:

![image](https://user-images.githubusercontent.com/70958837/222991503-21f8ced6-1036-47f3-8494-478c7c7a7968.png)

- Now you can edit this file, here is a quick example file:

![image](https://user-images.githubusercontent.com/70958837/222991534-bc823113-3d49-4d89-a5e1-b1c6f2fd0e09.png)

- Save the file, and then restart nginx service with ```sudo systemctl restart nginx.service```'

- And there you go! a quick and dirty settup of NGINX!