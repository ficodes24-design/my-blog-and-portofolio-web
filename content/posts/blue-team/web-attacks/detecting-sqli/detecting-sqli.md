+++
date = '2026-12-07T17:04:59+07:00'
draft = false
title = 'Detecting SQL Injection Attacks on website'
categories = ["Blue-Team"]
tags = ["website", "defender"]
summary = "Understanding how to detect SQL injections and the information needed for analysis"
+++
## What is SQL Injection Attacks
SQL injection are critical attack vector in web application because it target the database of the website, the weak web application database system will allows a malicious queries from the attacker. the queries entry point are the user-provided entry data such as the search bar,login form,signup form, etc. This attack could happened because the web application includes unsantized user-provided data in SQL queries.

![sqli image](sqli.png)

The framework we used today have a built it anti sql injection mechanism. However, we still came across SQL injection vulnerabilities because they use raw SQL queries are used. Sometimes the framework has an inherent SQL Injection vlunerability, or the framework is not used properly.

### Types of SQL Injections
There are 3 types of SQL injection
1. **In-Band SQLi (classic)**: When the SQL queries is send and responded in the same channel, we call this in-band sqli, this is easier on the 3 categories.
2. **Inferential SQLi (Blind SQli)**: SQL queries that receives a response that cannot be seen are called inferential SQLi. they are also called Blind SQL because the response cannot be seen.
3. **Out-of-band SQLi**: if the response is send through another channel, for example: if the attackers receives replies to the SQL queries via DNS, this is called out-of-band SQLi.

## What attackers can do after the attacks
1. **Authentication Bypass**
2. **Command execution**
3. **Exfiltration of sensitive data**
4. **Creating/Deleting/Updating of sensitive data**

## How to prevent SQL injection
1. **Use Framework**: it is very important to use framework since they have built in anti-sqli
2. **Keep the Framework Up-to-date**: Outdated framework might have vulnerabilities even beyond SQL injection, you should always update your framework especially security update.
3. **Always sanitize data from User**: Never trust data receives from user, always sanitize data data, even (headers, URls and etc), not just normal data
4. **Avoid the use of raw SQL queries**: raw SQl queries might not be as safe as framework's built-in security.

## Detecting SQL Injection
- **When inspecting a web request, checks all areas that come from the user**: As SQL injection are not limited to the form area, you should always checks the "User-Agent".
- **Look for SQL Keywords**: Look for any SQL queries looking keyword like "INSERT", "SELECT", "WHERE" in the data receives from the user.
- **Checks any Special Characters**: Look for aposthrophes ('), dashes (-) or parantheses, used in SQL or special characters commonly used in SQL attacks in the data receives from the user.
- **Familiarize yourself with the commonly used SQL Injection payload**: Althought, SQL injection changed depends on the web applications, attackers will use commonly used attacks payloads against SQL injection vulnerabilities. if you are familiar with these paylaods, you can easily detects SQL injection payloads

## Detecting Automated SQL Injection Tools
1. **Look at the User-Agent**: Automated tools always have their names and version recorded. you can look at the User-Agent to detect this automated tools. 
2. **Check the frequency of requests**: Automated tools are designed to send an estimated number of requests per second to test payloads as quickly as possible. A normal user might send 1 request per second, so looking at the number per second will tell you if its an atuomated tools or not.
3. **Look at the contents of the paylaod**: Automated tools usually includes their own name in the payloads. for example, an SQl injection payload sent by automated tool might look like this: **Sqlmap' OR 1=1** 
4. **If the payload is complicated**: This methods might not always works but usually their queries are complicated.

## What Important informations should we gather when SQL injection is detected
This is important when reporting a SQL Injection attack.
1. **Date**: we have to determine when the start of the attack happened.
2. **IP address**: The source IP address who did the attack.
3. **Was it successfull**: Determine whether the Attack is successful or not.
4. **Type of SQL Injection**: Is it Classic,Blind, or Out-of-band SQl Injection.
5. **Manual or automated**: As mentioned above the frequency of request per second and the complication of the SQL queries payload.

## A SQL Injection attacks Example.
- first we have to have the victim **web application access logs**.
- An **Access Logs** contains **Source IP address, date, requested URL, HTTP methods, user agent, and HTTP response code**.

![source letsdefend.io sql injection raw encoded](raw_accesslogs.png)

- from the example above we can see by a lot of % symbol it is still in the raw or **URL ENCODED** form, so what can we see from above, we can see that the request per second frequency is high, so it might be an automated attempt. now we need to remove the % encoding with a tool.

- what is **URL ENCODED**: when we request a page that contains special characters, these requests are not sent directly to the web server. Instead Our browser performs **URL encoding** ("Percent encoding") with special characters and replace those characters with a string that start with a % and contains 2 hexadecimal characters. So the pages that contains the  % symbol above are the replacement of the special characters and we need to decoded to reveals the special characters
 
![source letsdefend.io url encoded logs](url_encoded.png)

- We can detect that there are **SQL queries Keywords** such as **UNION, SELECT, AND, CHR**, so we are positive that it is an SQL injection attack

- Now to make it easier for analysis let's decode the **URL ENCODED** file using an online decoder, just search for "Online URL decoder". 

![source letsdefend.io url encoded logs](logs_decoded.png)

- Now that it is in the easier format, let's do an alaysis.

![source letsdefend.io url encoded logs 2](image.png)

1. We can see that the frequency requests per second of the attack are massive, meaning it is an automated attacks. 
2. And we can also tell that it is not an ordinary SQL queries, the payloads are complicated this support point #1.
3. The requests came from IP address 192.168.31.174.
4. The attack vector is the 'id=' parameters
5. We cannot determine if the response was successful or not as we have no information on the size of the response.

