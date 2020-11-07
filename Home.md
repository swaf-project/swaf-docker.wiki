# Welcome to the sWAF Wiki!

**sWAF** is a **simple Web Application Firewall** [docker image](https://hub.docker.com/r/swafproject/swaf), pre-configured to be easily used within your web services architecture.

It runs [NGINX](https://www.nginx.com/) as a dedicated reverse proxy embedding powerful WAF engines: [ModSecurity 3](https://www.modsecurity.org/), using [OWASP® ModSecurity Core Rule Set (CRS)](https://coreruleset.org/) rules, and [NAXSI](https://github.com/nbs-system/naxsi). It uses [acme.sh](https://acme.sh/) for Let's Encrypt and others free CA support.

_This Wiki will be improved continuously. Feel free to open issues, submit pull requests or discuss on - Discord channel to come -._

## Architecture

**sWAF** is a docker image acting as an infrastructure security asset ready to be deployed wherever into your network infrastructure:

**[Client]** --`hxxp(s)://drive.example.com`--> **[sWAF > rProxy+Security]** --`hxxp://a.b.c.d:6666`--> **[webservice1]**

TODO Improved examples.

### Main Features

* **NGINX** with:
  + **LibreSSL** & **TLS 1.3** support.
  + **ModSecurity 3** & **OWASP® ModSecurity Core Rule Set**.
  + **NAXSI**. (_Roadmap v0.2.0_)
* **acme.sh** for **Let's Encrypt** and others free CA support. (_Roadmap v0.2.0_)

# Table of Contents

[Home](Home)

[Deploy & Configure](Deploy-&-Configure)

* [Configuration Files](Deploy-&-Configure#Configuration-Files)
* [Custom Web Pages](Deploy-&-Configure#Custom-Web-Pages)
* [Certificates](Deploy-&-Configure#Certificates)
* [Log Files](Deploy-&-Configure#Log-Files)

[Build Details](Build-Details)

* TODO
