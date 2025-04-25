# Introduction to Server Load Balancing with HAProxy

For this lab, we will use the open-source software HAProxy for web-server load-balancing. HAProxy is used by many of the most popular sites on the Internet. I will need an HAProxy VM and 2 CentOS simple web servers. Our professor provided us with the VM images to set up this lab. 

![image](https://github.com/user-attachments/assets/a2173be1-d71d-48e3-b0c1-ca391e6e4ab6)


# Configure 2 Web Servers in VMWare

![image](https://github.com/user-attachments/assets/a8d2c890-ab85-4104-bae7-4b4dbfd59687)

* Download the CentOS-Apache-Base-VM (user: root, password: test3)   
  * Make a copy of the download - as you will need 2 CentOS-Apache-Base-VM's running
  * Start up a VM called "Server 1" using Bridged or NAT networking
  * Start up another VM (using the copy of the base VM) called "Server 2" using Bridged or NAT networking


```
# Log into the machines 
# Run dhclient to get an IP address on each

sudo dhclient
```

```
# Make sure that the 2 servers can ping each other before proceeding

ping 184.171.153.88
# or
ping 184.171.153.146 
```

```
# On each server, create a simple text file  /var/www/html/index.html with content that indicates the server-name/number
# Start httpd (systemctl start httpd) on both servers

sudo bash -c "echo 'This is Server 1' > /var/www/html/index.html"
# or 
sudo bash -c "echo 'This is Server 2' > /var/www/html/index.html"

sudo systemctl start httpd
sudo systemctl enable sudohttpd
```

![image](https://github.com/user-attachments/assets/b171cc02-b1e2-4b22-b5bd-077eadb8f781)
* From your workstation browser, verify that you can reach the website on both server IP addresses before proceeding


# HAProxy Server 

Similar process and commands to the previous section
* Download the HAProxy VM 
* Launch VM using Bridged or NAT networking
* Password: test3
* Run dhclient to get an IP
* Verify that you can ping the 2 web servers from the HAProxy server before proceeding
  * My HAProxy Server is 192.168.37.128

# Configuring Load Balancing in HAProxy

## Define the "Frontend"

In HAProxy - the "frontend: refers to the IP address that remote users will use to connect to the "balanced" servers.

On other vendor's Load Balancers, this is often referred to as the VIP (Virtual IP) as it is the IP address assigned to the pool of systems and not the physical servers themselves.  

In our lab - the IP address of the HAProxy server will be the VIP as it is handling the connections on behalf of the "backend servers"

```
vi /etc/haproxy/haproxy.cfg
```

Under "#define frontend" we will need to enter the following:
* `frontend web-srv-pool-1`  (this creates a VIP for a server pool call web-srv-pool-1
* `bind *:80`   (this says that the pool will use the HAProxy server's IP address and port 80)
* `default_backend web_servers`  (the backend servers group is called "web_servers")

## Define the Backend

Under the "# define backend" section in haproxy.cfg, enter the following
* `backend web_servers` (creates a backend group called "web_servers")
* `balance roundrobin`  (use the roundrobin method for load balancing)
* `server server1 ip_of_server1:80`
* `server server2 ip_of_server2:80`


Save your haproxy.cfg file
* restart haproxy service
* Use systemctl status haproxy to make sure haproxy is "active"

## Testing HAProxy

* From your workstation - browse to the HAProxy IP address
* You should see either the Server1 or Server2 web page
* Refresh - use different browsers etc. and you should see it switch between Server1 and Server2!

## Proof of Configuration 

![image](https://github.com/user-attachments/assets/4130cd53-e626-459f-ac22-b65d99e27764)

Submit screenshots of the Server 1 and Server 2 pages displayed in a browser with the HAProxy IP address

# Enable HAProxy Logging
Logging is important for Load Balancing monitoring and troubleshooting.  We will configue rsyslog to log HAProxy info to /var/log/haproxy.log

![image](https://github.com/user-attachments/assets/dfbb890b-d55e-432f-95e6-7dbfc5171e78)
* Configure rsyslog config file /etc/rsyslog.conf  
* `sudo systemctl restart rsyslog`
* `sudo systemctl restart haproxy`

![image](https://github.com/user-attachments/assets/a6db8eca-a06f-453f-95dd-d2ac3abf0475)

Do a "tail -f /var/log/haproxy.log" and make connections from your workstation browser to your "frontend". The connections should be logged. Then submit screenshot of haproxy log showing roundrobin connection attempts.

# Additional HAProxy Configurations

