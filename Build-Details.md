## Changelog

Change details are listed into [[CHANGELOG.md](https://github.com/swaf-project/swaf-docker/blob/master/CHANGELOG.md)].

## Packages Versions

**Versions given below correspond to the last [release](https://github.com/swaf-project/swaf-docker/releases) of sWAF.**

**sWAF** docker image is built on **[Alpine Linux](https://www.alpinelinux.org/)** [docker image](https://hub.docker.com/_/alpine/) version **3.12.0**.

### Alpine System Packages

TODO Report.

### Compiled Libraries & Binaries

|Library / Project|Version|
|--|--|
|[SSDEEP](https://github.com/ssdeep-project/ssdeep)|Last version from GitHub at build date|
|[ModSecurity-nginx connector](https://github.com/SpiderLabs/ModSecurity-nginx)|Last version from GitHub at build date|
|[ModSecurity](https://github.com/SpiderLabs/ModSecurity)|3.0.4|
|[Core Rule Set](https://github.com/coreruleset/coreruleset)|3.3.0|
|[NAXSI](https://github.com/nbs-system/naxsi)*|1.2|
|[LibreSSL](https://ftp.openbsd.org/pub/OpenBSD/LibreSSL/)|3.2.1|
|[NGINX](http://nginx.org/download/)|1.19.2|

\* [[NGINX 3rd Party Modules](https://www.nginx.com/resources/wiki/modules/)]

#### Compilation Resources

* <https://github.com/SpiderLabs/ModSecurity/wiki/Compilation-recipes-for-v3.x>

## Build Your Own Image

1. Get the last version of the code:

    ```shell
    git clone -b master --depth=1 https://github.com/swaf-project/swaf-docker
    ```

2. (Modify then) Build your own docker image:

    ```shell
    docker build -t <MYSWAF> .
    ```
