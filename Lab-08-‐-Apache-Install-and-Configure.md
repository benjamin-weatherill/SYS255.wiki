# Apache Installation and Configure

System: Centos 7

IP: 10.0.5.4

### Installation

On Centos, httpd is the http server daemon.

It can be installed with `sudo yum install httpd -y`

### Configuration

To access the web server, it must be let out of the firewall.

Either add ports 80/tcp and 443/tcp through the firewall or add the pre-defined services HTTP and HTTPS.

`sudo firewall-cmd --add-service=HTTP --permanent`

`sudo firewall-cmd --add-service=HTTPS --permanent`

To check use `firewall-cmd --list-all`

It should look similar to this:

![](https://i.imgur.com/s8gTvWP.png)



#### Html Files

The html files for you website, by default are stored in `/var/www/html`

There may be a default `index.html` in the folder already. You can replace this with your own code.



#### PHP Files

A simple web page with a short script like this is a good basic example of php and html code interacting. This file is called `index.php`

The code:

![](https://i.imgur.com/QMVxU9Z.png)

And the results:

![](https://i.imgur.com/Vh3ozdd.png)



### END
