+++
date = '2026-11-30T17:04:59+07:00'
draft = false
title = 'Guides to Determine if Email is a phishing attempt'
categories = ["Blue-Team"]
tags = ["email", "phishing", "defender"]
summary = "A deep dive analysis of a malicious phishing attempts"
+++

![Email Phishing](phish.png)

In cybersecurity email phishing is categorize as the **third stage** of attacking cycle, which is "Delivery". here are objectives that you must know before doing your email analysis:

### Objectives:
- Understanding email **Spoofing** techniques
- Understanding email **Parameters**
- Understanding email **Headers** Analysis
- **TOOLS** to use
- **Static** Analysis
- **Dynamic** Analysis
- **Additional** techniques

## Understanding spoofing techniques
Spoofing is a techniques of impersonation, in email attackers usually use a certain email to make them believable. Example of **spoofing** is using the company employees name or using the target company domain base to lure the victim into clicking and there are more which will be covered in this writings.

### Protocols
several protocols have been created to prevent the email spoofing techniques, the **SPF,DKIM, and DMARC** can be used to determined whether the sender's address is real or fake. some programs can check emails automatically. However, the use of these protocols is not mandatory or can cause problems in some cases.
- Sender Policy Framework (**SPF**)
- DomainKey Identified Email (**DKIM**)

### Tool
- **MXtoolbox** : can be use to obtained **SPF,DKIM,DMRAC,MX records**, you just need to visit https://mxtoolbox.com/SuperTool.aspx and it will like this:
![Mxtoolbox picture](mxtools.png)
- **WHOIS records** : can be used to check whether the SMTP IP address of the company is legit or not, this is for big institution who have their own mail server and SMTP address.

**Worth Noticing** : Althought some hackers doesn't use spoofing technique, they might hack corporate/personal email address to taraget the main individual in the company. such as **admin**

### Email Parameters
Many Parameters are needed to analyze phishing attack. The following parameters can give us an idea of the size of the attack and the target audience if we perform a search on the mail gateway

- **Sender address**: info@gmail.com
- **SMTP IP address**: 192.111.0.12
- **domain base**: @gmail.com
- **Subject**: sender address and SMTP address might constantly changing

**Note** in addition to the email numbers, it is necessary to know the recipient addresses and time information in the search results. if the same email are forwarded to the same users, their email address might have somehow be leaked and shared on site such as the pasteBin.

Attacker can find email using tools like The Harvester in kali linux, posting email address on websites could provide a potential attack vector for attackers, so it is recommended that such information is not explicitly shared.

if the email are sent out of office hours, the attacker might be from another time zone. By gathering this sort of informations, you can begin to figure out the nature of the attack.

## Headers
section of emails containing **sender,recipient,date** as well as **return-path** and **reply-to** and **Recieved**

### what does email Headers do?
Allows you to identify sender and recipient
on gmail usually **from** containing sender email address and **to** containing the target email address.

### Spam Blocker
It is possible to detect spam emails using header analysis and various other methods. This prevents user from receiving SPAM emails

### Allows you to tracks and email routes
it is important to track the route of an email address to see if it came from the correct address. If we see a lookalike legitimate address such as info@company.io it cannot be sure if it came from the domain of company.io or from the fake server that imitates the same name. We can use the header information to answer the question.

### Important Fields of Email Headers
 - **From**: The Sender
 - **To** : The Target
 - **Date** : The timestamp showing when the email was sent. 
              so if an email was sent on 16 November 2021 14:57:32 it will arrive
              16 November 2021 16:57:32 
 - **Subject** : The title or the topic of the email
 - **Return-Path** : Known as Reply-to, when you reply to an email, the reply is   sent to the address specified in the Return-Field
 - **Domain Key and DKIM** : Domain Key and DomaineKey Identified Email (DKIM) are email signatures that help email service providers identify and authenticate your emails, similar to SPF signatures.
 - **Message-ID** : Message-ID is a unique combination of letters and numbers that identifies each emails. One email for one Message-ID.
 - **MIME-Version** : Multipurpose Internet Mail Extension (MIME) is an internet coding standard, it convert any email attachment such as image,videos into text so that it can be sent as an email via SMTP (Simple Mail Transfer Protocol),
 - **Recieved** : The Received Sections Lists each email server that an email has passed through before arriving at the recipient's inbox. It's listed in reverse chronological order, the email server at the top is the last servers an email passed through, while the bottom is where the email originated
 - **X-Spam Status** : X-Spam status shows you the spam score of an email message. First, it highlight if a message is a spam, it then shows the score of the email and the spam treshold for the email.
 An email can either meet or exceed an Inbox's spam treshold, if it's too spammy and exceed the spam treshold, it's automatically classified as a spam and sent to the spam folders.

 ### How to acess Email Header
 Viewing Email Address varies across different OS, but the most common thing is to use your OS built in email app such as Outlook on windows and Mail on MacOs.
 
 If you use Gmail on website
 1. **Open the suspected Email**
 2. ***Click on the 3 dots on the right corner**
 3. ***Download the email to your desktop**
 4. **Open the email in your local email app**
 
 - **MacOS**
 5. **On MacOs Mail go to view on the top MacOs** 
 6. **go to message**
 7. **click on All Headers**

 - **Windows**
 6. **on Outlook File --> Info --> Properties --> Internet Headers**

 - **Linux/kali/MacOs Terminal** (fast way)
 ```bash
 grep -iE "^(From:|Return-Path:|Reply-To:|Received:|Authentication-Results:|X-Originating-IP:)" suspicious.eml
 ```
 - **Other online tools** (fast way)
 1. **MxToolbox Email Headers analyzer or Google Admin Toolbox MessageHeader**
    we can use Mxtoolbox.com to analyze if the mail server is legitimate relative to the domain used by the sender
    for example if "gmail.com" uses only "Google.llc" mail server on mxtoolbox while you see a private sketchy address
    like "101.99.94.1" then that email is malicious.

### are "from" and "return-path"/"reply-to" the same?
the answer is yes, they should be the same otherwise it could be malicious depending on the email sent.
we can know that if the email attaches some sketchy link or file, or asking for money, it is most likely malicious.

## Static Analysis technique
Static analysis in email phishing is the process of inspecting a suspicious email, its headers, embedded links, and attachments without opening links in a normal browser or executing any attached files. there are multiple ways to do static analysis but the most commons techniques are:

### 1. HTML link trick
Attackers can use html to hide malicious emails

![sourced letsdefend.io html trick example image](classic-static.png)

as you can see from the image above we can see that when we hover to the link, it reveals different link.

### 2. Virus-Total scan
if we search for URL in virus total and found out that the web address is safe, we have to look at the date when it is last analyze.

![sourced letsdefend.io virus total scan image](virustotal.png)

as seen in the image above,the red arrows showed that the date last analysis was 9 month ago, so we always have to check and do an analysis again by clicking on the blue arrowed button, attacker might check virus total for when the web address is still clean to prepare and turn it into a malicious web address to lure the victim. 

### 3. Cisco Talos Intelligence
**Cisco talos Intelligence** has search section where we can learn the IP address reputation. By looking at the SMTP address of the email in talos, we can see the reputation of the IP address and see if it is not blacklisted, or poor in score, if one of those condition met, we can assume that the server used by the attacker is either malicious or compromised.

![sourced letsdefend.io cisco talos intelligence image](cisco-talos.png)

Similarly, you can check SMTP server on VirusTotal or AbusedIPDB to find out if IP address has been involved in malicious activities in the past.

## Dynamic Analysis
Dynamic Analysis is checking malicious link or files by running them inside a sandbox environments machine and the changes inside that machine need to be examined to see if they are harmful or not. because running them inside a personal computer can be disastrous.

### 1. for safe checking
you can use online browser such as browserling to quickly check the web addresses in the email. This will prevent zero-day attack if the link attach to the email contain malicious file. But the downside is you will not know what the malware do if the malicious file is downloaded from browserling, then you will not be able to run it. And we need to know what the malware does in order to understand them for the need of thorough dynamic analysis.

### 2. the importance of changing email addresses when visiting a site

![sourced letsdefend.io email checking image](classic-static.png)

when visiting a link from email, you should check if there is any important information in the URL. for example if the website contains user email address, and the attacker knows that those email are valid, they then will use those email address to do more sophisticated social engineering in the later attacks, therefore is important to change information such as your email address before visiting link from your email.

### 3. Sandbox envrionments
There are a lot of sandbox environments out there, but the most commonly used are:

- VMRay
- JoeSandbox
- AnyRun
- Hybrid Analysis(Falcon Sandbox)

Malware can wait a certain amount of time to make detection more difficult. You have to wait for the malware to take action before you decide the file being scan is malicious or not. Also the Attacker don't need link or files to send malicious, the attacker can use image to hide malware to avoid detection by analysis tools.

## Additionals Techniques 
In addition to the phishing attack techniques above, Attacker could use normal legitimate website 
some of these includes:

### **Using services that offer cloud storage services such as google or microsoft** 
  - The attacker attempts to trick the users into clicking on google/microsoft drive links that appear to be harmless
        to trick the user into downloading malicious files.


### **Using services that allows the creation of free subdomains, such as Microsoft,WordPress,Wix,Blogspot**
  - Attackers try to deceive security products and analysts by creating free subdomain from these services. Since whois information cannot be searched using subdomain,, analyst can be tricks into believing that these addresses have been taken in the past and belongs to institution such as Microsoft,WordPress, and others.


### **From Applications**
  - Various services allows free-form creation, and attackers benefits from this, rather than creating a phishing site themselves. As the domain is usually harmless, it can be forwarded to the user without triggering anti-virus Software. Google form is an example of such a service. As the whois information shows that the domain is Google, the attackers can misslead analysts










