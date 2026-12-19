+++
date = '2026-12-11T17:07:40+07:00'
draft = false
title = 'Detecting IDOR Attack in web application'
categories = ["Blue-Team"]
tags = ["website", "defender","IDOR","SOC"]
summary = "Understanding how to detect IDOR attacks and the information needed for analysis"
+++
## What is a Local file inclusion (LFI)?
Local File Inclusion (LFI), is a security vulnerability that happened when a file is included without sanitizing the data obtained from a user. It's differ from RFI because the file that is intended to be included is on the same server as the web application is hosted on.

## What is Remote file inclusion (RFI)?
Remote File Inclusion (RFI), is the same as LFI a vulnerability that occurs when a file is included without sanitizing the data obtained from a user. But in RFI the included file is hosted on different server.

## How does LFI and RFI work?
Most of the web app injection attacks caused by the failure of web application to sanitize data received from the user. The difference is the type and target of the attacker. for example SQL injection targets the web application SQL database, Command injection attacks target the server Operating system, IDOR is when data received from the user is used to directly access objects. LFI and RFI vulnerabilities arise when data received from a user is used directly in the system or to include a file from a remote server.

### How could data received from a user be exploited to include a file?
because web technology have become very complex over time and unfortunately, any feature that is developed can be used for malicious purposes. For example, the language settings in web application can be used to include a files based on the data received from the user.

![source letsdefend.io](image.png)

if we examine the php code above, we can see that, the attacker is targeting the website desired languge and the 'language' parameter is the injection door to include a file.

in a normal situation the web application will work as intended. For example, if "en" is entered as "language" parameter, we will received the file shown below
 ```bash
 website/en/php.home
 ```
However, if an attacker enter the payloads below in the "language" parameter, the web application will unfortunately display the "/etc/passwd" file to the user

```bash
/../../../../../../../../etc/passwd%00
```
in the website
```bash
//../../../../../../../../etc/passwd%00/home.php
```
so the "../" is used to get to the parent directory, since the attacker doesn't know what directory the web application are stored, this "../" will access the root directory, which is the very bottom of directory in most operating system shell. the end of the string is "%0" so that any string after it will not be read by the web application in this case the "home.php" will be ignored.

## How attackers use RFI and LFI?
- **Executing Code**
- **Disclosure of sensitive information**
- **Denial of Service**

## How to prevent LFI and RFI?
The most effective way to prevent lFI and RFI is to sanitized data received from the user. This is because client-based control are easy to bypassed. Therefore, you should always implement your controls on both the client and server side.

## Detecting LFI & RFI based attack?
- **Examine all fields of a web request from a user**
- **Look for any special characters**: Look for any special characters within the data recieved from the user, such as '/'. '.', '\'
- **Becomes familiar with a file commonly used in LFI attack**: In an LFI attacks, the attackers read a file from the server, knowing a critical file names in the server will help you detect the attacks.
- **Look for acronyms such as HTTP and HTTP**: In RFI attacks, the attacker allows the user to inject their file on their device and allows the file to run.
-  To host a file, the attackers usually set up a small web-server on their own device and displays the file using an HTTP protocol. You should therefore look for notations such as "http" to help you detect RFI attack.

