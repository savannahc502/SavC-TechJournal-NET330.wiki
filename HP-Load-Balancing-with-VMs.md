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
sudo systemctl enable httpd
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

# Configure Health Checks
Monitoring services on the backend servers to see if they are still responding can be an important component of server load balancers.  If a service is unresponsive, it is useful if the load balancer does not send any packets to that system.

HAProxy monitors systems through Health Checks.  By default, the HAProxy server tests the service on each backend server ever 2 seconds (configurable).  These tests can be simple TCP connections or more detailed checks to see if a certain protocol (e.g. HTTP) is responding or if a particular resource is returned (e.g. words on a web page).

## Enable Health Checks for the Backend Servers

```
# Edit the haproxy.cfg file
vi /etc/haproxy/haproxy.cfg
```
* In the "backend" section add "check" after the server definitions
  * `server             www01 10.0.0.31:80 check`
* Save the file and restart haproxy

## Test Health Check for Down Servers

Run a `tail -f /var/log/haproxy.log`
* shutdown Server2
* Wait for a bit and monitor the log

![image](https://github.com/user-attachments/assets/3f6c044d-237f-4dfa-887f-9950453390a0)
* You should see a "server2 is Down" message
* Try and connect to the Frontend IP - you should only get Server1 responses
* Restart Server2 (don't forget dhclient and to restart httpd)
* You should see "server 2 is Up" message

## Test Health Check for Down Services

Repeat the steps above (B.) but instead of shutting down Server 2 - just stop httpd

![image](https://github.com/user-attachments/assets/b2a62996-f429-45eb-bfdc-99f4b4db679b)
* Submit screenshots of the haproxy.log showing server 2 going down and up again


# Additional HAProxy Configurations

Many backend servers do not use standard ports so change the web server Apache listening ports on server1 and server2 from 80 to 8008
* Update ports in /etc/httpd/conf/httpd.conf 
* Update HAproxy for the changed ports
  * Frontend connection should still be port 80
* Update the firewall on the web server(s) to allow port 8008 (firewall-cmd command)

***
![image](https://github.com/user-attachments/assets/2194ed17-6434-4ed2-baad-d1b232113075)

![image](https://github.com/user-attachments/assets/e9d851bc-d423-4c7e-b291-558fcb9eda9b)

Screenshots of server listening on port 8008 (can browse directly to server using http://ip_of_server:8008 

***

![image](https://github.com/user-attachments/assets/b99f9ad7-e024-4ae5-b821-d68ab34e8111)

![image](https://github.com/user-attachments/assets/8cb08551-7470-4ba9-8333-b68e2a1f0489)

Screenshots of HAProxy balancing correctly (browsed to Frontend IP)

***

Update the HTTP Checks to look for specific URL
* Edit haproxy.cfg
* Under the "backend web_servers" configuration - add a httpchk option to perform a HEAD request for /index.html
* HEAD requests will pull down the headers for that URL (not the whole file) so if index.html is not there, it will fail
* Apache supports Virtual Hosts, so you will also need the "Host:" header
* Syntax of option httpcheck
  * option httpchk METHOD URL Protocol\r\nHost:any_domain_name
  * METHOD is HTTP Method (HEAD,GET,PUT...)
  * \r\n is for a new line
  * example: option httpchk HEAD /status/check.html HTTP/1.1\r\nHost:slb-lab.com
* You only need to add this line once.  It defines an option for any server that is being "check"-ed
  * For example, a backend server section might look something like:

![image](https://github.com/user-attachments/assets/c2f76554-ca3b-482e-a425-b0c0c7ae1cfe)
* Remember - the url has to be a page that exists on your server (/index.html in this lab)

![image](https://github.com/user-attachments/assets/13fe934f-512e-4752-8524-043ac7db89e1)


When you have the correct line, Restart HAProxy
* tail -f /var/log/haproxy.log
* rename /var/www/html/index.html on server 1 or server 2
* You should see a Layer 7 Down message in HAProxy
* change back to index.html and HAProxy should mark server as UP

![image](https://github.com/user-attachments/assets/99810ca3-1988-48b4-82bf-13cce4aee9a0)

Screenshot of logfile showing Layer 7 Down/Up messages