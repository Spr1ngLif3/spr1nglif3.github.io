---
title: TryHackMe Whiterose - Writeup
description: Be careful sharing your credentials!
tags: THM CTF Writeup
---

Today we'll take a look at the [Whiterose challenge](https://tryhackme.com/room/whiterose) from TryHackMe, described as *"Yet another Mr. Robot themed challenge"*.

## Recon

First of all, let's perform a port scan with `nmap -sV $MACHINE_IP`:

```shell
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.7 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    nginx 1.14.0 (Ubuntu)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```
We notice a web application running on nginx on port 80. When we try to connect to it, the browser gives us the correct domain name to use: `cyprusbank.thm`. So, to establish the connection correctly, we need to add the name to the `/etc/hosts` file on our machine. To do this:

```shell
$ sudo vim /etc/hosts

Add "$MACHINE_IP -tab- cyprusbank.thm" at the end and save
```
Now, by visiting `http://cyprusbank.thm`, we can see the homepage, which is under maintenance.

![homepage](/assets/images/whiterose/homepage.png)

There is nothing interesting on this page, so we have to continue enumerating the machine by looking for subdomains. I used Gobuster and SecLists with this command:
```shell
$ gobuster dns --domain cyprusbank.thm --wordlist /usr/share/wordlist/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
```
The result was the `admin.cyprusbank.thm` subdomain, so I added it to `/etc/hosts` as previously explained and reached this login page:

![login](/assets/images/whiterose/login.png)

## Tyrell's phone number

We land on the `/login` page of the app. The challenge description gives us the credentials `Olivia Cortez:olivi8` that we can use to access the app. With this, we see some financial data about members of the Deus Group, but the phone numbers are censored, so we need more privileges to read Tyrell's phone number.

![data_censored](/assets/images/whiterose/data_censored.png)
![search_censored](/assets/images/whiterose/search_censored.png)

Navigating through the app, we can find a Messages page that shows a chat history. Looking at the URL, we can see an **IDOR vulnerability** in the `c` parameter, which controls how many of the latest messages are shown on the page. Even worse (for them), an admin user shared a password with the whole chat.

![chat](/assets/images/whiterose/chat2.png)

With those credentials, we can log out and log back in with admin access to the platform and see Tyrell Wellick's phone number in cleartext.

![data](/assets/images/whiterose/data.png)

## User flag

With the admin access, we unlocked a new page called `Settings` where we can modify the password for a specific user. The form on this page sends a POST request with two values (`name` and `password`). Intercepting the request with Burp and sending a request without the `password` value gives us some information: the functionality is handled by ExpressJS and the printed error suggests it may be vulnerable to [**Server Side Template Injection**](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Server%20Side%20Template%20Injection/JavaScript.md).
So I used this payload to test the vulnerability:

```http
name=hacker&settings%5Bview%20options%5D%5Bclient%5D=true&settings%5Bview%20options%5D%5BescapeFunction%5D=1;return%20global.process.mainModule.constructor._load('child_process').execSync('id');
```

The server returned the output of `id`. Then I checked whether BusyBox was available and got a **BusyBox reverse shell**.

![id_payload](/assets/images/whiterose/id_payload.png)
![revshell](/assets/images/whiterose/revshell.png)

The shell runs as the `web` user, and the user flag is inside its home directory.

![user_flag](/assets/images/whiterose/user_flag.png)

## Root flag

While looking for privilege escalation paths, I found that the `web` user can run `sudoedit` as root. The command `sudoedit --version` gave me the version of the `sudo` program on the machine (1.9.12p1), which is vulnerable to [CVE-2023-22809](https://morgan-bin-bash.gitbook.io/linux-privilege-escalation/sudoedit-privilege-escalation).
This CVE lets me open and edit any file on the system (including `/etc/sudoers`) with root privileges by setting an environment variable to the command I want to execute.

![sudo](/assets/images/whiterose/sudo.png)

With this I directly printed the root flag.

![root_flag](/assets/images/whiterose/root_flag.png)

## Conclusions and Mitigations

This scenario was possible because some basic rules were not followed:
- Client side = attacker side (don't rely on URL parameters to control access to sensitive data).
- Don't share credentials with anyone.
- Sanitize user input, even if it comes from an admin.
- Keep the system up to date.
- Don't give root privileges to non-root users who don't need them.

With that said, this challenge was fun and helped me to understand the **importance of reconnaissance and privilege escalation techniques**, areas where I still need more practice.

Thanks for your attention and happy hacking! <3
