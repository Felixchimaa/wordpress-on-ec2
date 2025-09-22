# WordPress Deployment on AWS EC2

This project demonstrates how I deployed and configured **WordPress** on an **AWS EC2 Ubuntu server** using the LAMP stack (**Linux, Apache, MySQL, PHP**).

---

##  Steps Taken
1. **Launch EC2 Instance**  
   - Ubuntu 22.04 LTS, connected via SSH.

2. **Install Apache & PHP**  
   ```bash
   sudo apt update
   sudo apt install apache2 php libapache2-mod-php php-mysql -y
