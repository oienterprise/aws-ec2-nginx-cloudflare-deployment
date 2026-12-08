Troubleshooting & Technical Notes

This document records selected technical challenges encountered during the AWS EC2 web server deployment, along with the approaches used to investigate and resolve them.

The purpose is to document the technical decisions and troubleshooting processes involved in bringing the deployment to completion.

1. AWS Key Pair Transfer

Challenge: The AWS-generated private key was downloaded onto the Windows host machine, while the SSH connection needed to be initiated from Ubuntu running inside VirtualBox.

Investigation & Resolution:

* Created a shared folder between Windows and VirtualBox.
* Transferred the .pem private key into the Ubuntu environment.
* Moved the key into the SSH directory.

mkdir -p ~/.ssh
cp /media/sf_AWS-Keys/*.pem ~/.ssh/

Applied restrictive permissions:

chmod 400 ~/.ssh/*.pem

Outcome: The private key was accessible from Ubuntu and ready for SSH authentication.

2. AWS Authentication & Remote Connectivity

Challenge: Establishing access to the EC2 instance required the correct authentication method and private key.

Investigation & Resolution:

Used the AWS-generated key pair to authenticate the remote connection through SSH.

ssh -i ~/.ssh/Virtualbox-key.pem ubuntu@YOUR_PUBLIC_IP

The correct EC2 public IPv4 address and Ubuntu login user were required.

Outcome: Successfully established a secure remote connection from Ubuntu VirtualBox to AWS EC2.

3. Verifying the Correct EC2 Instance

Challenge: Multiple EC2 instances were available, making it important to confirm that the new instance was being accessed rather than an older one.

Investigation & Resolution:

Compared the public IPv4 address displayed in the AWS EC2 console with the public IP returned from the connected server.

curl -4 ifconfig.me

Outcome: Confirmed that the connection was reaching the intended EC2 instance.

4. NGINX Response & HTML Output

Challenge: When testing NGINX through the terminal, the response appeared as HTML source code rather than a formatted webpage.

Investigation & Resolution:

Used:

curl http://localhost

Identified that curl retrieves the raw HTTP response, whereas a web browser renders the HTML visually.

Outcome: Confirmed that NGINX was responding correctly. The default welcome page was subsequently viewed through a browser.

5. External HTTP Connectivity

Challenge: A running NGINX service does not automatically mean that it is accessible from outside the EC2 instance.

Investigation & Resolution:

Reviewed the AWS Security Group inbound rules and configured HTTP access through port 80.

Tested the server using the EC2 public IPv4 address in a web browser.

Outcome: Successfully accessed the NGINX welcome page externally.

Technical Lessons

The deployment provided practical experience in:

* Managing private keys across different operating systems.
* Understanding key-based authentication.
* Configuring remote Linux access.
* Verifying cloud instance identity.
* Distinguishing local service availability from external network accessibility.
* Understanding HTTP responses and browser rendering.
* Diagnosing connectivity issues across cloud infrastructure.

⸻

Related Project: AWS EC2 Web Server Deployment