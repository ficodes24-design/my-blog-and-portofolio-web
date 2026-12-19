+++
date = '2026-13-10T17:04:59+07:00'
draft = false
title = 'Detecting Command Injection'
categories = ["Blue-Team"]
tags = ["website", "defender","command-injectioin"]
summary = "Understanding How to detect command injection"
+++
## What is Command Injection?
It is when the website cannot sanitize data received from the user, and those data are passed directly to the operating system shell.

![source letsdefend.io](image.png)

The attackers priority is to take control of the system. by injecting through unsanitize vulnerability. A misconfigured web app can cause an attacker to have access with admin rights because the command the attacker sends uses the right of the web application user.

## How does command injection work?
As mentioned above, command injection happened when data received from user is not santiized. Supposed we have a web application that copies the user files into a "\tmp" folder. In PHP this would look like this.

```php
<?php
$file_name = $_POST['file_name']
$output = shell_exect('cp $file_name /tmp/')
?>
```
Under normal circumstances, if used correctly, the application will work normally. For example, if we upload file called "example.txt" it will be copied normally to "/tmp" folder.

So what if we upload a file called "example;ls;.txt", what will happen then?
the command will be
```bash
cp example;ls;.txt
```
that would be three commands;
1. **cp example** : for copying files, if the parameter are not entered correctly it will not work correctly.
2. **ls** : for listing directory
3. **.txt** : this is not a command is just that to bypass the file format requirements

![sourced letsdefend.io](image-2.png)

the user doesn't receives the command output, so the attacker cannot see the files in the directory, but the operating system successfully executes the command.

as you can see, the **ls** command has been executed, which means attacker might inject something more malicious like "letsdefend;shutdown;.txt" on the web server OS. this would shutdown the machine used byt the web application.

that shutdown alone can cause a massive income loss for the web application let alone a more malicious payload such as info stealer or maybe spyware capabilities or even worse a sophisticated malware that locks all files even locks the OS.

## How attackers can exploit command injection attack
As mentioned by the previous explanation, Attacks on an Opearting System happened by exploiting command injection vulnerabilities. This means that the web applications and other components on the server are at risk.

## How to prevent command injection attack
 - **Always sanitize data received from the user**: Never trust anything received from a user, not even a file name!
 - **Limit user Privilages**: Whenever possible, set web application user right at a lower level. Few web applications require users to have administrator right.
 - **Use virtualization platform such as docker**

## Detecting command injection attack
We should now understand the severity of command injection vulnerability. Command Injection if goes undetected can cause heavy casualties such as losing a great deal of money and reputation.

Actually, there are more than one ways:
 - **When examining web request, look at all the areas**: The command injection vulnerabiity might be in different areas depending on how the web application works. Therefore, you should checks all areas of the web request.
 - **Look for keywords related to terminal language**: checks the data received from the user contains any terminal languages such as **ls, cp, cd, shutdown, dir, type, cat, etc.
 - **Learn about commonly used command injection payloads**: When attackers discovers a command injection attacks, they usually create a reverse shell to make their work easier. Therefore, knowing commonly used command injection payload will make it easier to detect command injection attack.

## A Detection Example
in this example we will be looking at web **HTTP requests** instead of access logs.
```http
GET / HTTP/1.1
Host: yourcompany.com
User-Agent: () { :;}; echo "NS:" $(</etc/passwd)
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: close
```
1. Looking at the HTTP request Headers above, we can see that it is requesting yourcompany.com.
2. It is a GET requests
3. the User-Agent however, contains suspicious command injection terminal language instead of informations about the browser and opearting system is used by the client browser. the NS stands for shellshocks, it is security vulnerability disclosed in 2014 and had a major impact. Shellshock comes from bash somehow executing environment variables unintentionally, it is a great example for a command injection attack.
4. The contents of the file '/etc/passwd' are returned to the attacker as 'NS' in the HTTP response header when the bash command, which is in the user agent, is executed.

