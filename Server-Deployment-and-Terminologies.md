### What is a Reverse Proxy? And why should we use it?

This link is very descriptive - http://www.apachetutor.org/admin/reverseproxies

#### Example -

Company example.com has a website at www.example.com, which has a public IP address and DNS entry, and can be accessed from anywhere on the Internet.

The company also has a couple of application servers which have private IP addresses and unregistered DNS entries, and are inside the firewall. The application servers are visible within the network - including the webserver, as "internal1.example.com" and "internal2.example.com", But because they have no public DNS entries, anyone looking at internal1.example.com from outside the company network will get a "no such host" error.

A decision is taken to enable Web access to the application servers. But they should not be exposed to the Internet directly, instead they should be integrated with the webserver, so that http://www.example.com/app1/any-path-here is mapped internally to http://internal1.example.com/any-path-here and http://www.example.com/app2/other-path-here is mapped internally to http://internal2.example.com/other-path-here. This is a typical reverse-proxy situation.

---

### WSGI

WSGI is the Web Server Gateway Interface. It is a specification that describes how a web server communicates with web applications, and how web applications can be chained together to process one request.

WSGI is a **Python standard** described in detail in [PEP 3333](https://www.python.org/dev/peps/pep-3333/).

---

### CGI, WSGI etc. etc.

[How Python (or any language) web frameworks, WSGI and CGI fit together](https://stackoverflow.com/a/520194)

---

### Servlets vs CGI vs ASP

https://way2java.com/servlets/java-made-clear-15-advantages-of-servlets-over-cgi-and-asp/

---

### Difference between Apache httpd and Apache Tomcat

[StackOverflow - Difference between the Apache HTTP Server and Apache Tomcat?](https://stackoverflow.com/a/30645)

[What is Tomcat? Is it a Web Server? What can Tomcat do? How is it different than Apache Web Server?](http://web.archive.org/web/20150308063943/http://www.tugay.biz/2014/11/what-is-tomcat-is-it-web-server-what.html)

[StackOverflow - Is Apache Tomcat built on Apache Web Server platform?](https://stackoverflow.com/a/582173)

---

### Running Apache httpd/Nginx as a proxy for Apache Tomcat

[How to set up Apache webserver proxy in front of Apache Tomcat on Red Hat Linux](https://linuxconfig.org/how-to-set-up-apache-webserver-proxy-in-front-of-apache-tomcat-on-red-hat-linux)

[How To Configure Nginx as a Reverse Proxy for Apache Tomcat Server](http://yallalabs.com/linux/how-to-configure-nginx-as-a-reverse-proxy-for-apache-tomcat-server/)

---

### Proxy and Reverse Proxy

https://httpd.apache.org/docs/current/mod/mod_proxy.html

Forward Proxies and Reverse Proxies/Gateways