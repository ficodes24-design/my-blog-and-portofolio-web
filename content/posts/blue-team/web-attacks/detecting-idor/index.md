+++
date = '2026-12-10T17:01:59+07:00'
draft = false
title = 'Detecting IDOR Attack in web application'
categories = ["Blue-Team"]
tags = ["website", "defender","IDOR","SOC"]
summary = "Understanding how to detect IDOR attacks and the information needed for analysis"
+++
## What is IDOR?
Insecure Direct Object Reference (IDOR) is a vulnerability caused by the absence or the improper use of an authorization mechanism. it allows one user to access an object that belongs to another. It was the number one vulnerability listed in 2021 OWASP.

![source letsdefend.io](image.png)

## How IDOR works?
IDOR is not caused by the unsantized data received from the user like other commonly vulnerabilities. Instead, it is a manipulation of parameters sent to the web application by attackers. It allwos attackers to gain access to an object that doesn't belong to them, and its then able to read, modify, or delete the contents.
**Example**:
Imagine a web application have a **id=** parameter, like
```URL
https://www.example.com/get_user_information?id=1
```
the "Id=1" parameter will contains information about the user with the id 1 in the database.
by changing id=1 to id=2, the attacker can access other user with the id 2 that belongs to other user available in the database.

This happened when the web application does not check that the "id" value belongs to the person making the request. then anyone can make that request and see the user information. This information is called IDOR.

Attackers can access items that do not belongs to them, it could anything other than user information, it could be documents/files, financial transaction, organization/tenants IDs, and internal database objects like messages, orders, and support tickets.

## How attackers take advantage of IDOR?
What an attacker can do is limited by the scope of an IDOR vulnerability. However it is motly pages where a user's information is received. what can they do if they get an IDOR:
- Steals Users informations.
- Access unauthorized documents.
- Modify or delete or other unauthorized actions to other users or anything that can be access through the IDOR vulnerabiity.

## How to prevent IDOR
Always checks that the person making the request is authorized to provide secure environment without an IDOR vulnerability.
In addition, unnecessary parameters should be removed and only the minimum number of parameters should be taken from the user. If we think about the previous example, we don't need to get the "id" parameters. Instead getting an id from the user, we can use the session information to identify the person making the request.

## Detecting IDOR Attacks.
IDOR Attacks are harder to detect than other attack, This is because it doesn't contains payloads such as XSS/command injection.

HTTP response will help identify the IDOR, however HTTP response will not log for several reasons. This make it difficult to identify IDOR attacks.

A number of methods can be used to identify IDOR attacks, such as:
- **Checks all parameters**: an IDOR can exist at any parameters, checking them all is mandatory
- **Look at the number of request made to the same page**: When Attackers discovers an IDOR vulnerability, they usually want to access the information of all other users, so they typically performs a brute-force attack. this is why you may see many requests at the same page from one source.
- **Try to find the pattern**: Attackers will plan an attack to reach all objects. Since they will be performing an attack on successive and predictable values, such as whole numbers, you can try to find pattern in the requests you see. for example if you see request like id=1,id=2,id=3, you should be suspicious.

### A Detection Example:
Below is a server running wordpress logs.

![source letsdefend.io](image-1.png)

This i more straightforward as it is not URL encoded, we can just analyze it.
1. from the logs above we can see that the "wp-admin/user-edit.php?user_id=" contains information about registered wordpress users. It might seem normal to be able to access this page, in fact if you have more than one "user_id" registered, you might be able to access it with more than one "user_id" parameter. But is abnormal to have so many different "user_id" paramters.
2. so we have an IDOR attacks. we can see that the requests are from cloudflare, which means the web application that we have the access logs is using a service provided by cloudflare. so the requests are being sent to the web application through cloudflare.
3. The fact that we see a requests of 15-16 times means that, the attacks was carried by an automated device/tools. If we see from User-Agent we can see that it says "Wfuzz/3.1.0", so this is one of fuzzing tool that mostly/oftenly used by attackers for automatic vulnerablilty scanning. So not only we discovered that it is an automated attacks, we also discovered the tool they use for the attack.
4. Now we want to see if the attack is successfull or not?, in order to know this easily we have to get access to the http response page. Since we only have the logs, we can know it from the response size in the access logs.
5. As we mentioned earlier, the requested page displayed user information, information such as username, surename, and the total size of the username, and the total size of the usernames will not be the same. Therefore we can ignore the requests with the response size of 479 bytes.
6. Looking at the request with the response sizes 5691 and 5692, we can see that the response code is 302 (redirect). Successfull web request are usually returned with the code 200. so we can assume that the attack was unsuccessful. However this information alone cannot determine that the attack is unsucessful.
7. there are 10 with the response size of 5692 and 4 with the response size 5691.
8. As we mentioned before, there is a very small chance that the information on the sum of all the information on requested page such as user name,surename, and username will be the exact same. This increase the likelihood that the attack was unsuccessful.

