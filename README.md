# Smart Home Automation with Cloud + IoT Security

- A Smart Home IoT network has smart lights, cameras, and appliances connected to a cloud server.
- Homeowner controls devices via a website. through a secure mobile app (Application Layer)
- Firewall blocks unknown devices from connecting to IoT appliances.
- IoT traffic is properly encrypted (Presentation Layer).
- Persistent sessions (Session Layer) allow remote control of appliances.
- If a hacker PC tries to access IoT devices, firewall should deny

# OSI Layers Focus:

- Application: IoT web app
- Presentation: SSL/TLS data encryption.
- Session: Persistent login sessions for homeowners.

![Logo](https://raw.githubusercontent.com/varadisthedev/Smart-Home-Automation-with-Cloud-IoT-Security/main/images/diag.png)

# How to login to the portal? and how to make it work?

- you can either use the trusted pc (ip 192.168.1.61) or the smartphone (ip 192.168.1.10) to log into the iot cloud server.
- i recommend using the smartphone to demostrate proper remote access. click on smartphone>desktop>web browser>enter the server ip as the url (ip 192.168.1.1)
- this will direcly open a login portal. login with the username and pass (admin/admin)
- now you will be able to access the iot server. showing all the iot devices.
- in the same page, you can also view conditions which ive set. whenever the door is unlocked and opened, something happens.
- try to unlock the door and see what changes. and try locking + closing the door again
- iot devices will be automatically turned on. if they dont, then it must be a cisco side of issue, try accesign the server again and turning on/off equipements manually for once. worked for me.

# In case if a hacker tries to log in the IOT server

- to simulate this situation, i have added a hacker pc to the network (see ip 192.168.6.2)
- as every other ip in the network which includes all the IOT devices + smartphone + one trusted pc with ip (192.168.1.61) are included to the allow list of IOT server firewall
- this makes it so that, no other ip can access the IOT server. including the hacker ip (see ip 192.168.6.2)
