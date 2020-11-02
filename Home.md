# Welcome to the sWAF wiki!

**sWAF** is a **simple Web Application Firewall** [Docker image](https://hub.docker.com/r/swafproject/swaf), pre-configured to be easily used within your web services architecture. It runs [NGINX](https://www.nginx.com/) as a dedicated reverse proxy embedding powerful WAF engines: [ModSecurity 3](https://www.modsecurity.org/), using [OWASP® ModSecurity Core Rule Set (CRS)](https://coreruleset.org/) rules, and [NAXSI](https://github.com/nbs-system/naxsi). It uses [acme.sh](https://acme.sh/) for Let's Encrypt and others free CA support.

## About

### Why sWAF

A lot of people are **self-hosting** their own cloud infrastructure (using Nextcloud, Synology, QNAP, a cloud lease server or home-made solutions...), but we can never be too much paranoid about web security for a lot of good reasons. Too much time security is left on background, or only by using some basics - but not sufficient - options, and applications are published to the Internet with fully exposed ports.

That's why **sWAF** is here to offer a **simple WAF** Docker image acting as an infrastructure security asset ready to be deployed wherever into your network infrastructure:

**[Client]** --`hxxp(s)://drive.cloud.me`--> **[sWAF > rProxy+Security]** --`hxxp://a.b.c.d:6666`--> **[webservice1]**

### Main Features

* **NGINX** with:
  + **LibreSSL** & **TLS 1.3** support.
  + **ModSecurity 3** & **OWASP® ModSecurity Core Rule Set**.
  + **NAXSI**. (_Roadmap v0.2.0_)
* **acme.sh** for **Let's Encrypt** and others free CA support. (_Roadmap v0.2.0_)

### Links

* Homepage: [[swaf-project.github.io](https://swaf-project.github.io/)]
* Git Repository: [[https://github.com/swaf-project/swaf-docker.git](https://github.com/swaf-project/swaf-docker.git)]
* Docker Hub: [[swafproject/swaf](https://hub.docker.com/r/swafproject/swaf)]
* Issues Tracker: [[Bugs & Support](https://github.com/swaf-project/swaf-docker/issues)]
* Documentation: [[Wiki](https://github.com/swaf-project/swaf-docker/wiki)] or [[Clone Wiki Documentation](https://github.com/swaf-project/swaf-docker.wiki.git)]

## Build Details

Build on **[Alpine Linux](https://www.alpinelinux.org/)** [Docker image](https://hub.docker.com/_/alpine/).

Details of used packages versions is listed [below](#build-packages-versions).

### Releases

* Releases are built in [[swafproject/swaf](https://hub.docker.com/r/swafproject/swaf)] repository on Docker Hub. Checkout releases in [[Releases Page](https://github.com/swaf-project/swaf-docker/releases)].
* `master` branch is continuously built in [[swafproject/swaf-dev](https://hub.docker.com/r/swafproject/swaf-dev)] repository on Docker Hub.

### Development

Last development image version (based on master HEAD):

[![Docker Image Version](https://img.shields.io/docker/v/swafproject/swaf-dev?sort=semver&logo=docker)](https://hub.docker.com/r/swafproject/swaf-dev)
[![Docker Image Size](https://img.shields.io/docker/image-size/swafproject/swaf-dev?sort=semver&logo=docker)](https://hub.docker.com/r/swafproject/swaf-dev)

### Changelog

Change details are listed into [[CHANGELOG.md](CHANGELOG.md)].

## Table of Contents

TODO