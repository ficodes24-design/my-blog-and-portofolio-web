+++
date = '2026-12-08T17:04:59+07:00'
draft = false
title = 'Detecting XSS (Cross Site Scripting)'
categories = ["Blue-Team"]
tags = ["website", "defender", "xss"]
summary = "Understanding How to detec XSS attacks"
+++
## What is Cross Site Scripting (XSS)?
Cross-site scripting (XSS) is a type of injection-based web security vulnerability that can be incoporated into legitimate web applications, allowing malicious payload to be executed

![source letsdefend.io xss](xss.png)

Today, most framework used to develop web application have taken preventives measures against xss attacks. However, we still see XSS vulnerability today because frameworks are sometimes not used, or the framework itself has an XSS vulnerability and the data coming from the user is not sanitize properly.

## Types of XSS
There are 3 types of XSS:

1. **Reflected XSS (Non-persistent)**: This is non persistent xss where the xss request must be present in the requests. It is the most common type of XSS.
2. **Stored XSS (persistent)**: This type of XSS is where the attacker can upload XSS payload permanently in the web application. compared to other type, store XSS is the most dangerous type of XSS.
3. **DOM based XSS**: DOM based XSS is an XSS attack where the attack payload is executed as a result of modifying the DOM "environment" in the victim browser used by the original client-side script so that the client-code runs in an "unexpected" manner. (OWASP)

## How does XSS works?
Like other web attacks methods, XSS is a vulnerability that is caused by a lack of data sanitization. It occurs when the data received from the user is sent in the response without being sanitized.

![source letsdefend.io](image.png)

in the example php code above. What it does is very simple, it is basically displays whatever it is entered in the "user" parameter. If we enter "LetsDefend" it will displays "hello, LetsDefend" as the User.

![source letsdefend.io](image-1.png)

the attack happened when there's no control mechanism for the user parameter. This means that whatever we put in the User paramter will be included in the HTTP response we receives back including the malicious alert payload like the below image.

Payload: 
```Javascript
<script>alert(1)</script>
```
![source letsdefend.io](image-2.png)

Let's emphasize this again, this happened because the valued enter by the user is not validated, the attacker can enter any javascript script and get the result they want. another question is what if the attacker want to redirect the user to another site?, the payload will look like this
```Javascript
<script>window.location=’https://google.com’</script>
```
this is what it looks like after we enter the script 
https://letsdefend.io/xss_example.php?user=%3Cscript%3Ewindow.location=%27https://google.com%27%3C/script%3E

![source letsdefend.io](image-3.png)

this is just an example, the attacker will redirect these into a more dangerous link that they set up.

## How attackers take advantage of XSS Attacks

XSS might not be as dangerous as other attacking methods due to only a client-side attack, but bear in mind that it can do more dangerous things than you think.

- Steal a user session informations
- Capture credentials 
- ETC

## How to prevent XSS vulnerability

- **Sanitize data coming from the user**: If the user were to input, processed and/or store data, then we need to at least do an "HTML Encoding" using special characters. Only then it can be stored.
- **Use Framework**: A lot of framework has a security feature for defending against XSS attack
- **Use Framework correctly**: Almost all frameworks came with sanitation features. You should always use the security sanitation feature correctly for defending against XSS.
- **Keep framework up-to-date**: Framework can have a vulnerability too, and that is why they always patched thsoe vulnerabilities in their security update. Always update your framework so you don't miss out on their security patched updates.

## Detecting XSS Attacks

According to study Acuentix, web applications are 75% most common attack in cyber attack. And Xss is among the most tested vulnerabilities. so here are how to detect it:

- **Look for XSS keywords**: the best way to detect xss is looking for keywords such as "alert", "scripts" and etc
- **Learn about the most commonly used XSS attack**: Attackers tend to use the same payloads for testing vulnerabities before exploititng an XSS vulnerabilities, and they tend to use paylaods that other attackers found vulnerabilities in the internet. Therefore you need to familiarize yourself with commonly used XSS payloads as well as learning the new documented found XSS vulnerabilities on the internet.
- **Check for the use of special characters**: Check data coming from user such as the special characters coomonly used in XSS payloads. less than "<" or greater than ">" characters.

## An Example of Detection
In this example we will use apache server running wordpress access log. 

![source letsdefend.io ](image-4.png)

let's examine the access logs aboved.
1. first let's look for some xss keywords, right off the hood we found there's script,"prompt", and "console.log".
2. second is to determine the page and the paramter, we see that it is in "/Blog" and the parameter is "s=" which usually stand for "search" in wordpress.
3. we see that it is still encoded in URL encoding and we need to decode it using a online decoder.

![source letsdefend.io](image-5.png)

after that lets determine further

![source letsdefend.ip](image-6.png)

4. we can see from the timeline the attack were fast and not done by human 
5. we also find python Urlib, that means it is positive for using python as a tool for automated XSS scanning.
6. we cannot find the ip address because they use cloudflare because wordpress has partnered with cloudflare and the attacks use multiple ip address or multiple attack at once we are not sure, it seems like multiple ip address attacks. so the logs shows it is coming from cloudflare.
7. we do not as well know that if the attack were successful because we havne't have access to the response.

