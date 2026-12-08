AWS EC2 Web Server Deployment | NGINX & Cloudflare

Project Overview

An end-to-end cloud deployment project involving the provisioning of an AWS EC2 instance, Linux server configuration, NGINX web server deployment and domain management through Cloudflare.

The project involved establishing secure remote access from a local Ubuntu environment running in VirtualBox, configuring the cloud infrastructure and making the hosted website accessible over the internet.

The objective was to gain practical experience deploying and managing a Linux-based web server using cloud infrastructure and networking services.

Technologies & Services

Technology	Purpose
AWS EC2	Cloud infrastructure and server hosting
Ubuntu Linux	Server operating system
Oracle VirtualBox	Local virtualisation environment
AWS Key Pair	Secure private-key authentication
SSH	Remote server connectivity
NGINX	Web server
Cloudflare	Domain registration and DNS management
AWS Security Groups	Inbound network traffic control
HTTP	Web communication protocol

Project Implementation

1. AWS Infrastructure Provisioning

* Created and launched a new Ubuntu EC2 instance.
* Generated an AWS key pair for secure instance access.
* Configured the required network settings and inbound security rules.

2. Secure Remote Access

* Transferred the AWS-generated .pem private key from Windows into Ubuntu VirtualBox using a shared folder.
* Configured the SSH directory to store the private key.
* Applied restrictive file permissions.
* Established a secure SSH connection to the EC2 instance using key-based authentication.

3. Linux Server Configuration

Updated the Ubuntu package lists:

sudo apt update

Prepared the server for software installation.

4. NGINX Installation & Service Management

Installed NGINX:

sudo apt install nginx -y

Started the NGINX service:

sudo systemctl start nginx

Verified the service status:

sudo systemctl status nginx

Confirmed that NGINX was running successfully.

5. Network & Security Configuration

Configured the AWS Security Group to allow inbound HTTP traffic through port 80.

This enabled external browser requests to reach the NGINX web server hosted on the EC2 instance.

6. Domain & DNS Management with Cloudflare

Used Cloudflare for domain registration and DNS management.

* Registered and managed the project domain.
* Configured the domain’s DNS records.
* Directed domain traffic towards the AWS EC2 public IPv4 address.

7. Deployment Testing & Verification

Tested the web server locally:

curl http://localhost

Verified that NGINX returned its default HTML response.

Accessed the EC2 public IPv4 address through a web browser and confirmed that the NGINX welcome page was accessible externally.

Skills Demonstrated

* AWS cloud infrastructure provisioning.
* Linux server administration.
* AWS key-pair authentication and SSH.
* Linux file permissions.
* Package management and software installation.
* NGINX service management.
* AWS Security Group configuration.
* HTTP and network connectivity.
* Cloudflare domain and DNS management.
* Server testing and deployment verification.

Project Outcome

Successfully deployed a Linux-based NGINX web server on AWS EC2, established secure remote administration from Ubuntu VirtualBox and configured Cloudflare for domain and DNS management.

The project demonstrated practical experience working across cloud infrastructure, Linux administration, networking and web server deployment.

Repository Documentation

For additional technical information about challenges encountered during implementation and their resolutions, see TROUBLESHOOTING.md.

⸻

Project Status: Completed

Technologies: AWS | Ubuntu | VirtualBox | SSH | NGINX | Cloudflare
