# RStudio-Server

## Installation

* see: https://www.rstudio.com/products/rstudio/download-server/

### Debian/Ubuntu

*tested using Ubuntu 16.04*

<details>
<summary>Module List</summary>
```tested using Ubuntu 16.04```
</details>



`sudo add-apt-repository "deb http://ftp5.gwdg.de/pub/misc/cran/bin/linux/ubuntu xenial/"` to get the latest release of R

`sudo apt-get install r-base` install R

`wget https://download2.rstudio.org/rstudio-server-1.0.136-i386.deb` download RStudio-Server

`sudo gdebi rstudio-server-1.0.136-amd64.deb` install RStudio-Server

### RHEL/Fedora

*tested usind Fedora 25*

`sudo dnf install R-core`

`sudo wget https://download2.rstudio.org/rstudio-server-rhel-1.0.136-x86_64.rpm`

`sudo yum install --nogpgcheck rstudio-server-rhel-1.0.136-x86_64.rpm`


## Zugriff auf RStudio-Server

via: `http://<server-ip>:8787`


## Verbindung zur DB

* in Ubuntu 16.04: Paket `libpq-dev` installieren um das Paket `RPostgeSQL`installieren zu können

Benötigte Pakete:
```r
install.packages("RPostgreSQL")
```

Abfragen:
```r
library(RPostgreSQL)

drv <- dbDriver("PostgreSQL")
con <- dbConnect(drv, dbname = "bibliotheken", 
                 host = "HOST", port = PORT,
                 user = "USER", password = "PASSWORD")
                 
df <- dbGetQuery(con, "SELECT * FROM ???;")
```

## Links

* [RStudio Server Pro Administrator’s Guide](https://s3.amazonaws.com/rstudio-server/rstudio-server-pro-1.0.136-admin-guide.pdf)
* [Accessing RStudio Server Open-Source](https://support.rstudio.com/hc/en-us/articles/200552306-Accessing-RStudio-Server-Open-Source)