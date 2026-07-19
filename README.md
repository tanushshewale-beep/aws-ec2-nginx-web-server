
# 🚀 Production Linux Web Server on AWS EC2

## 📌 Project Overview

This project demonstrates how to deploy a production-ready Linux web server on AWS EC2 using Ubuntu and Nginx.

The website is hosted on an EC2 instance and made publicly accessible using an Elastic IP.

---

## 🛠️ Technologies Used

- AWS EC2
- Ubuntu Linux
- Nginx
- SSH
- Bash
- Elastic IP
- Security Groups
- VPC

---

## ✨ Features

- Launched an Ubuntu EC2 instance
- Connected securely using SSH
- Installed and configured Nginx
- Hosted a static HTML website
- Configured Security Groups
- Assigned an Elastic IP
- Verified public access through browser

---

## 📂 Project Structure

aws-ec2-nginx-web-server/
│
├── index.html
├── README.md
└── screenshots/

---

## 📚 Commands Used

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl restart nginx
cd /var/www/html
sudo nano index.html
```

---

## 🎯 Skills Demonstrated

- AWS EC2
- Linux Administration
- Bash
- SSH
- Nginx
- Networking
- Elastic IP

---

## 👨‍💻 Author

Tanush