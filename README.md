# Welcome to Devops Quest01
***

## Task
The goal of this quest is to acquire, configure, and verify a custom domain name as the foundation for a complete email system
(sending and receiving) while applying Devops security best practices(strong passwords, avoiding untrusted/hidden-fee services, and protecting sensitive information)
For ex00 (My Devops Journey Domain Name), the task is to submit the active domain name inside ex00/my_domain.txt.

## Description
The domain : fohouotech.com has been delegated to Cloudflare DNS management and verified as active across public DNS servers:
- Domain: fohouotech.com
- Nameservers: piotr.ns.cloudflare.com, sneh.ns.cloudflare.com
- Submission file: ex00/my_domain.txt
DNS propagation was verified using nslookup -type=ns fohouotech.com (and Cloudflare dashboard confirmation), and the file contains only the bare
domain name without protocol or special characters.

## Security
To protect the domain registrar and Cloudflare accounts, access is secured using a strong, unique password and
 two-factor authentication (2FA), ensuring DNS records cannot be tampered with and sensitive credentials remain 
 strictly private.

## Installation
No software installation is required for this exercise. Verification can be performed using standard DNS lookup tools such as whois or nslookup.

## Usage
TO inspect the submitted domain name:
```
cat ex00/my_domain.txt
nslookup -type=ns fohouotech.com
```
Or using whois:


```
whois fohouotech.com | grep -i "name server"
```

### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
