## 1. Hosting
I use smallest Standard Droplet from DigitalOcean (1vCPU, 1GB RAM, 25GB SSD) for 5$/mo. 
[Referral Link](https://m.do.co/c/79380110cc20). There are few ways how to make droplet (clean server, container, pre-configured by one-click apps), I created mine by choosing clean server.

Tips during creation: 
* create droplet with monitoring enabled
* add public ssh key to allow connecting from your computer

Follow these guides after creation:
* [Initial ubuntu 18.04 server setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04)
* You can set external firewall instead of inside server [DigitalOcean firewall](https://cloud.digitalocean.com/networking/firewalls)

My system of choice is Ubuntu 18.04 with PostgreSQL, Gunicorn and Nginx. Good, battle-tested stack.
[Complete how-to-setup-tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04).


## 2. Domain
I use domain from [Namecheap](https://www.namecheap.com). I got one for 1$/year. Only tricky part is to set DNS servers to 'Custom DNS' that direct to DigitalOcean. [Tutorial on DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-point-to-digitalocean-nameservers-from-common-domain-registrars#registrar-namecheap)

In addition I created a new record A, pointing to my hostname, and CNAME pointing to www alias [Docs on DigitalOcean](https://www.digitalocean.com/docs/networking/dns/how-to/manage-records/)

**DNS records**
```
CNAME www.subdomain.example.com is an alias of subdomain.example.com
CNAME www.example.com is an alias of example.com
 
A subdomain.example.com directs to <your server IP>
A example.com directs to <your server IP>
NS example.com directs to ns1.digitalocean.com.	
NS example.com directs to ns2.digitalocean.com.	
NS example.com directs to ns3.digitalocean.com.
```

## 3. SSL for domain
Follow [DigitalOcean tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04)


## 4. Continuous Integration
I connected my project with CircleCI 2.0.

## CircleCI 2.0 configuration

#### *BUILD SETTINGS / Environment Variables*:

Set variables:

    DEPLOY_COMMAND "<alias for dir and virtualenv> && git fetch --all && git checkout --force origin/master && poetry install"
    SSH_HOST ip-address-of-server
    SSH_USER username

Alias example:

   alias school="source ~/.virtualenvs/school/bin/activate && cd ~/path-to-repo"

#### *PERMISSIONS / checkout SSH keys*

Authorize github deploy

#### *PERMISSIONS / SSH Permissions*

Copy private ssh key from server
