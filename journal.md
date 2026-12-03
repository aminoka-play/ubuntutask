Level 1
Installed Nginx, started the service and enabled it to launch automatically. Checked that the default Nginx welcome page opens.

Level 2
Added quiz.lab and www.quiz.lab to /etc/hosts with the address 127.0.0.1. Tested both domains using ping.

Level 3
Created /var/www/quiz and cloned the Git repository into it. Configured an Nginx server block and enabled the website.

Level 4
Created a custom 404 page and configured Nginx to block hidden files and folders. Tested the 404 status and access to .git.

Level 5
Ran the release script and used git pull to deploy version 2. Confirmed that the dark mode button works. Nginx reload was not needed because only website files changed.

Level 6
Enabled UFW firewall. Set the default incoming policy to deny and allowed SSH on port 22 and HTTP on port 80.
