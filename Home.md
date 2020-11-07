# Welcome to the sWAF Wiki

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

## Deploy & Configure

Go directly to the [next page](Deploy-&-Configure) for all details.

## Third-Parties

This project uses third-party resources. Below are their associated licensing terms:

* **Alpine Linux**

    © Copyright 2020 Alpine Linux Development Team all rights reserved.  
    <https://www.alpinelinux.org/>

    with Alpine Linux installed packages referenced in [[Build Details](Build-Details)] page.

* Compiled libraries and tools referenced in [[Build Details](Build-Details)] page.

* The **sWAF Project** logo is a [photo](https://unsplash.com/photos/Yre4PGYWCNE) by [Sebastiaan Stam](https://unsplash.com/@sebastiaanstam) on [[Unsplash](https://unsplash.com/)] ([License](https://unsplash.com/license)).

* **Shields.io** - Badges as a service [![CC0-1.0 license](http://i.creativecommons.org/p/zero/1.0/88x15.png)](https://raw.githubusercontent.com/badges/shields/master/LICENSE)

    <http://shields.io/>  
    <https://github.com/badges/shields/>

* **Simple Icons** - Icons as a service [![CC0-1.0 license](http://i.creativecommons.org/p/zero/1.0/88x15.png)](https://raw.githubusercontent.com/simple-icons/simple-icons/master/LICENSE.md)

    <https://simpleicons.org/>  
    <https://github.com/simple-icons/simple-icons/>