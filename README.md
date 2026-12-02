# Deploying a Website on AWS EC2 with Nginx

A static website (CloudSpace) hosted on an Amazon EC2 Ubuntu server, served by Nginx with HTTPS, a firewall, and key-based SSH access.

## Tools used
AWS EC2, Ubuntu, Nginx, OpenSSH, UFW, OpenSSL

## Architecture
Browser → Elastic IP → EC2 security group (22, 80, 443) → UFW → Nginx → /var/www/mysite

## Steps

1. **Launched the EC2 instance:** Ubuntu, t3.micro, eu-north-1, with a new key pair.
2. **Security group:** SSH (22) from my IP only; HTTP (80) and HTTPS (443) open to the internet.
3. **Connected over SSH:** `ssh -i ec2-project-key.pem ubuntu@<ELASTIC_IP>`
4. **Installed Nginx:** `sudo apt update && sudo apt install nginx -y`
5. **Uploaded the site:** `scp -i key.pem -r * ubuntu@<ELASTIC_IP>:/var/www/mysite/`
6. **Set permissions:** `sudo chown -R www-data:www-data /var/www/mysite` and `sudo chmod -R 755 /var/www/mysite`
7. **Configured Nginx:** custom server block (see `config/nginx-mysite.conf`) with a custom 404 page.
8. **Elastic IP:** attached so the public address survives stop/start.
9. **Host firewall:** `ufw allow OpenSSH`, `ufw allow 'Nginx Full'`, `ufw enable`
10. **SSH hardening:** password authentication disabled (key-only login).
11. **HTTPS:** self-signed certificate with OpenSSL; HTTP redirects to HTTPS.

## Screenshots
![Instance running](screenshots/instance-running.png)
![Security group rules](screenshots/security-group.png)
![Nginx status](screenshots/nginx-status.png)
![UFW status](screenshots/ufw-status.png)
![Site over HTTPS](screenshots/site-https.png)

## Challenges and fixes
- **"Permissions too open" on the .pem key (Windows):** fixed with `icacls` to remove access for other users.
- **Images not loading risk:** the `images/` folder was owned by `ubuntu` with mode 700; fixed with `chown` and `chmod 755`.
- **Running server commands in local PowerShell:** learned to tell the local prompt (`PS C:\...`) from the server prompt (`ubuntu@ip-...`).
- **No domain for HTTPS:** used a self-signed certificate; browsers show a warning. With a domain, I would use Let's Encrypt (certbot).

## What I learned
Launching and managing virtual machines, Linux server administration, layered firewall rules (security group plus UFW), SSH key authentication, and cloud deployment.

## Notes
The server was terminated after submission, so the IP used during testing is no longer in use. Private keys are not included in this repository.
