# AWS EC2 + NGINX + Cloudflare Deployment

A small end-to-end deployment project: I provisioned an Ubuntu server on AWS EC2, administered it over SSH from Ubuntu running in VirtualBox, installed NGINX, opened it to the internet through a security group, and put my domain `oissa.dev` in front of it with Cloudflare DNS and SSL/TLS.

![Architecture](screenshots/architecture.png)

## The project

| Part | What I used |
| --- | --- |
| Cloud server | AWS EC2, Ubuntu |
| Web server | NGINX, HTTP port 80 |
| Remote access | SSH with an AWS key pair (`.pem`), from Ubuntu in VirtualBox |
| Network control | AWS security group — SSH 22, HTTP 80 |
| Domain + DNS | Cloudflare, `oissa.dev` |
| SSL/TLS | Cloudflare Flexible mode |

## How I built it, in order

### 1. Domain ready in Cloudflare

I registered and set up `oissa.dev` in Cloudflare first, so DNS was ready to point at the server once it existed.

![oissa.dev ready in Cloudflare](screenshots/01-cloudflare-domain-ready.png)

### 2. EC2 instance and security group

I launched an Ubuntu EC2 instance with a key pair for SSH access. The security group controls what can reach it, so I set the inbound rules deliberately: SSH on port 22 for my admin access, HTTP on port 80 for web traffic. Nothing else open.

![Security group inbound rules: SSH 22 and HTTP 80](screenshots/02-security-group-rules.png)

### 3. SSH access from VirtualBox

The `.pem` key downloaded to my Windows host, but I wanted to work from Ubuntu in VirtualBox. I set up a shared folder between Windows and the VM, copied the key into `~/.ssh/`, and locked its permissions down:

```bash
mkdir -p ~/.ssh
cp /media/sf_AWS-Keys/*.pem ~/.ssh/
chmod 400 ~/.ssh/*.pem
ssh -i ~/.ssh/Virtualbox-key.pem ubuntu@<EC2_PUBLIC_IP>
```

With multiple instances in the account, I verified I was on the right one by comparing the public IP in the EC2 console with what the server itself reported:

```bash
curl -4 ifconfig.me
```

### 4. Install and start NGINX

On the server:

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl status nginx
```

Then I tested it locally before trusting the network path:

```bash
curl http://localhost
```

`curl` returns the raw HTML rather than a rendered page — that's expected, and it confirmed NGINX was responding.

### 5. Test on the public IP

With port 80 open in the security group, the NGINX welcome page loaded in the browser on the instance's public IP. Server side done.

![NGINX welcome page on the public IP](screenshots/03-nginx-welcome-ip.png)

### 6. Domain timeout — the interesting part

Pointing the domain at the server didn't work first time: `oissa.dev` timed out in the browser even though NGINX was serving fine on the IP. That split the problem cleanly — the server and security group were proven good, so the fault was in the domain/DNS/SSL layer in front of it.

![oissa.dev timing out](screenshots/04-domain-timeout.png)

### 7. Cloudflare SSL/TLS set to Flexible

In Cloudflare I set the SSL/TLS encryption mode to **Flexible**, so Cloudflare encrypts traffic between the visitor and Cloudflare while talking to my origin over HTTP on port 80 — which is what the server was actually serving.

![Cloudflare SSL/TLS Flexible mode](screenshots/05-cloudflare-ssl-flexible.png)

### 8. Live on the domain

After that change, the NGINX welcome page loaded on `oissa.dev` itself. End to end: browser → Cloudflare → EC2 → NGINX.

![NGINX live on oissa.dev](screenshots/06-nginx-welcome-domain.png)

## Troubleshooting notes

Full notes are in [`networking/TROUBLESHOOTING.md`](networking/TROUBLESHOOTING.md). The short version:

- **Key in the wrong OS** — solved with a VirtualBox shared folder and `chmod 400` on the `.pem`.
- **Which instance am I on?** — compared console IP against `curl -4 ifconfig.me` from the server.
- **HTML in the terminal** — `curl` shows raw response; the browser renders it. Both are correct.
- **Running ≠ reachable** — NGINX can be up locally while the security group still blocks the outside. Test localhost, then public IP, then domain, in that order.
- **Domain timeout with a working server** — when the IP works and the domain doesn't, look at DNS/SSL in front of the server, not the server.

## What this project shows

- Provisioning and administering a Linux server on AWS EC2
- Key-based SSH authentication and private-key file permissions
- Security group rules scoped to exactly the ports needed
- NGINX installation and service management with `systemctl`
- Layer-by-layer connectivity testing: localhost → public IP → domain
- Cloudflare domain, DNS and SSL/TLS configuration

## Future improvements

- Serve a real site instead of the default NGINX page, with a proper server block
- HTTPS on the origin too (Full/Strict mode) instead of Flexible
- Restrict SSH to my own IP instead of a broad range
- Elastic IP so the DNS record survives instance stop/start
