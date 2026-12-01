---
title: "Hacking: Where To Start?"
description: Simple suggestions for hacking the planet
tags: Hacking Guide CTF
pinned: true
---
After some years spent in cybersecurity, I collected a lot of resources and links related to this topic. At the same time, I received a lot of requests from people outside the field asking for advice on how to start their journey in this world. This time, I took these requests seriously and decided to answer all the questions I can, giving the most complete path I can to anyone starting to learn cybersecurity.

>I'm only listing **free resources**, unless stated otherwise.

## Prerequisites: computer basics
First of all, the aspiring hacker needs strong computer science basics:
- How a computer works
- What an Operating System is (especially Linux)
- At least one programming language, in depth
- How computer networks work

There are so many YouTube videos, online guides, books and articles covering these topics, but I want to share my favourites. The absolute classic and fundamental resources to study these topics are the [Harvard CS50 Course](https://www.youtube.com/playlist?list=PLhQjrBD2T383q7Vn8QnTsVgSvyLpsqL_R) and FreeCodeCamp (both the [platform](https://www.freecodecamp.org/) and the [YT channel](https://www.youtube.com/channel/UC8butISFwT-Wl7EV0hUK0BQ)). These two are a great starting point, and FreeCodeCamp is also useful for learning more complex topics.

## The best way to learn hacking
Now it's time to talk about cybersecurity skills and how to get them. But first, a note about the method:

>The **best way** to learn this art is **by doing**.

This is why the most used learning format in cybersecurity is *CTF/Wargames*. *CTF* stands for *Capture The Flag* and describes a competition format where players have to **hack something directly to learn how to hack it**. The specific way to hack can vary depending on the technique you want to learn, but there is one thing in common: **FLAGS!** Every challenge hides a *string of characters like `X{stuff}`* that you need to find to solve it and earn points. With this said, I want to share **two important pieces of advice** related to this way of learning:
1. **CTFs can be competitive** (sometimes with prizes), but the important thing is **not to focus your energy on winning against other hackers, but on competing against yourself**. Personally, I don't like competitive environments very much, and my best hacking experiences were when I forgot about the competition and just tried to learn new things.
2. **The point of CTFs is that you don't know how to win before you start**. Struggling to find the solution is intended: what matters is how you approach the challenge and how you try to solve it. So don't give up after a few problems; maybe take a break and try again after some time.

With that said, CTFs can be weird, hard and frustrating sometimes, but they are really fun and addictive (plus, you gain real experience and know-how from them).

## Starting points
Now, let's take a look at my advice for starting to learn hacking. These first three recommendations are the most general platforms: they let you get a taste of more or less every area of this field and figure out what to focus on next. I want to suggest *3 platforms, from the easiest to intermediate level*.
### TryHackMe
This is the **most beginner-friendly platform** in the hacking industry. Its main purpose is to teach you all the basics, with different *rooms* where you can find:
- **Walkthroughs** of single techniques or lessons
- **Challenges** with one machine/site/software to hack
- **An entire network of machines** for more complex challenges

The site is not only for red teamers and there are a lot of rooms for blue and purple teams. The platform is free but there are some features and rooms accessible only with a subscription, like pre-made learning paths, some newer and more difficult rooms, etc. If you want to start with a free account, I recommend taking a look at [this article](https://tryhackme.com/resources/blog/free_path) where you can find a detailed *starting path with totally free rooms* for learning all the basics and more without spending a cent.

This is the link for the site: [https://tryhackme.com/](https://tryhackme.com/)
### Pwn College
This site is perfect if you want to **learn more technical and specific stuff**, in a **clean and minimal environment**. I suggest trying it *only if you have solid knowledge of Linux and SSH*, because the site is entirely based on these technologies, and it's better not to rely only on the browser interface it provides.
On this platform there is less guidance than on THM and the challenges are more similar to CTF competitions. Here you can find modules that group challenges to master single techniques, often harder and more complex than THM. The fantastic thing is that Pwn College is **totally free** and without premium subscriptions. The main path is outlined by a *belt system* similar to martial arts, which adds a competitive and addictive element.

This is the link for the site: [https://pwn.college/](https://pwn.college/)
### HackTheBox
This is the **gold standard for CTF competitions**. HTB is the most famous CTF platform: classic challenge format (*no guidelines, only flags*), *enormous community* and *competitive rankings with seasons*. If you want to practice your skills in a realistic environment, this is the best place to do it: push a button, the machine starts and you can start breaking it, that's it.
While it's great for practicing, I recommend playing with its machines after building strong basics and methodology: this platform is not designed to teach you directly, but to give you real use cases. This can be frustrating at the beginning, so be sure you can handle it.

This is the link for the site: [https://www.hackthebox.com/get-started](https://www.hackthebox.com/get-started)

## Next steps
After trying these platforms, I think that the best thing to do is to specialize a little to understand more complex techniques, even if they are related to more specific subjects.

For this reason, after a small general section, I've grouped some resources I collected over the years to learn more specific subjects (like cryptography, reverse engineering, hardware hacking, etc.), hopefully giving a path to people who want to keep growing their knowledge in this world.
### General
- [CyLab Academy (PicoCTF)](https://cylabacademy.org/) - general CTF platform
- [BreachLab](https://breachlab.org) - general advanced CTF platform
- [OpenSecurityTraining](https://opensecuritytraining.info/) - free courses for advanced reverse engineering/hardware hacking
- [CTFtime](https://ctftime.org/) - global leaderboard and catalog for CTF players and events
- [HackTricks](https://hacktricks.wiki/en/index.html) - wiki for some hacking techniques
- [Pentest wiki Github repo](https://github.com/nixawk/pentest-wiki) - wiki about a lot of pentest topics
- [VulnHub](https://www.vulnhub.com/) - catalog of vulnerable virtual machines to host and hack locally
- [DEFCON Forum](https://forum.defcon.org/) - the most important forum in the hacker world, with discussions, resources and communities about whatever topic
- [PagedOut! zine](https://pagedout.institute/) - interesting zine with small articles from famous hackers from all over the world
- [No Starch Press](https://nostarch.com/) - the best book publisher about security topics
- Hacking conferences, great places for community and interesting topics (check their YT channels):
	- [DEFCON](https://defcon.org/)
	- [CCC - Chaos Computer Club](https://www.ccc.de/en)
	- [Black Hat](https://blackhat.com/)
	- [hardwear.io](https://hardwear.io/)
- [YT - David Bombal](https://www.youtube.com/@davidbombal)
### Web application
- [PayloadsAllTheThings GitHub repo](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master) - the absolute web hacker bible
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - free courses from the creator of Burp Suite
- [OWASP Juice Shop](https://owasp.org/projects/juice-shop) - vulnerable site to practice all techniques
- [Hacker101 CTF](https://ctf.hacker101.com) - web/mobile CTF by HackerOne
- [OverTheWire - Natas](https://overthewire.org/wargames/natas) - classic web wargame series
### Cryptography
- [CryptoHack](https://cryptohack.org) - the best cryptography CTF platform
- [OverTheWire - Krypton](https://overthewire.org/wargames/krypton) - classic cryptography wargame series
- [Cryptopals](https://cryptopals.com) - cryptography wargame
- [An Introduction To Mathematical Cryptography](https://link.springer.com/book/10.1007/978-0-387-77993-5) - the bible for every cryptographer (not free)
### Reverse engineering (rev)
- [crackmes.one](https://crackmes.one/) - archive of rev CTF challenges
- [ReRange](https://rerange.org) - introductory CTF challenges with writeups
- [CrackMe GitHub repo](https://github.com/mrhery/CrackMe) - CTF collection about license check evasion
- [The Ghidra Book](https://nostarch.com/ghidra-book-2e) - comprehensive book about the Ghidra decompiler (not free)
- [The IDA Book](https://nostarch.com/idapro2.htm) - comprehensive book about the IDA disassembler (not free)
### Pwn (binary exploitation)
- [Nightmare](https://guyinatuxedo.github.io/index.html) - enormous resource for learning binary exploitation techniques with famous challenges
- [OverTheWire - Narnia & more](https://overthewire.org/wargames/) - classic Pwn wargame series
- [pwnable.kr](http://pwnable.kr/play.php) - advanced pwn wargame
- [ROP Emporium](https://ropemporium.com/) - pwn challenges focused on Return-Oriented Programming
- [YT - LiveOverflow](https://www.youtube.com/@LiveOverflow)
### Network
- [cmdchallenge](https://cmdchallenge.com/) - fun Linux command browser game
- [UnderTheWire](https://underthewire.tech/) - PowerShell-based wargame for Windows security
- [Hacker101 docker module](https://www.hacker101.com/sessions/docker_hacking.html) - docker hacking basics course
- [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/) - app for understanding communication protocols
### Hardware
- [BLE CTF v1](https://github.com/hackgnar/ble_ctf) - CTF based on Bluetooth security (requires hardware)
- [BLE CTF Infinity](https://github.com/hackgnar/ble_ctf_infinity) - continuation of the BLE CTF (requires hardware)
- [WiFi CTF](https://null-byte.wonderhowto.com/how-to/play-wi-fi-hacking-games-using-microcontrollers-practice-wi-fi-attacks-legally-0238563/) - article about CTF based on WiFi (requires hardware)
- [Learn SDR](https://gallicchio.github.io/learnSDR/) - complete Software Defined Radio course
- [SDR with HackRF](https://greatscottgadgets.com/sdr/) - course about SDR and HackRF board
- [WHID hardware tools](https://www.whid.ninja/projects) - open source hardware hacking tools made by Italian hackers
- [Microcorruption](https://microcorruption.com/) - advanced embedded security CTF
- [DEFCON 32 Beginner's guide to IoT hacking](https://youtu.be/YPcOwKtRuDQ) - YT video about getting started with IoT hacking
- [Grand Idea Studio](https://grandideastudio.com) - official portfolio of one of the most important hackers who ever lived
- [The Hardware Hacking Handbook](https://nostarch.com/hardwarehacking) - the bible for hardware hackers (not free)
- [YT - stacksmashing](https://www.youtube.com/@stacksmashing)
- [YT - Colin O'Flynn](https://www.youtube.com/@ColinOFlynn)
### Lock picking
- [Lock Pickers United belt system](https://lpubelts.com/#/locks) - site to understand the lock pick community seniority system (karate belts are used for this purpose)
- [Reddit r/lockpicking](https://www.reddit.com/r/lockpicking) - the largest lockpicking community on Earth
- [Practical Lock Picking](https://shop.elsevier.com/books/practical-lock-picking/ollam/978-1-59749-989-7) - the bible for lock picking (not free)
- [YT - DeviantOllam](https://www.youtube.com/@DeviantOllam)
- [YT - LockNoob](https://www.youtube.com/@LockNoob)
### Aerospace
- [DEFCON Aerospace village](https://www.aerospacevillage.org/) - official site with resources and community
- [HTB Hack The Orbit Path](https://www.hackthebox.com/blog/hack-the-orbit-satellite-exploitation-track) - series of CTF challenges by VisionSpace
- [Hack-A-Sat library GitHub repo](https://github.com/deptofdefense/hack-a-sat-library) - resources from the most famous satellite hacking competition
- [Hack-A-Sat learn page](https://hackasat.com/learn/#hacking) - more resources from Hack-A-Sat
- [Getting Started in Satellite Hacking - DEFCON Forums](https://forum.defcon.org/node/232077) - discussion with resources and community about satellite hacking
- [NASA F-prime Docs](https://fprime.jpl.nasa.gov/latest/docs/user-manual/overview/01-full-intro/) - documentation for NASA's software framework
- [NASA cFS GitHub repo](https://github.com/nasa/cFS) - Core Flight Software framework used by NASA
- [The Spacecraft Hacker's Handbook](https://nostarch.com/spacecraft-hackers-handbook) - the only space hacking book that I found (not free)

## Conclusions
First of all, I want to say a big "Thank you" to the hacking community: this world is full of great people, both as hackers and as human beings, and this article is my way of expressing my gratitude.

I hope to update this collection in the future, maybe with your suggestions: I want to maintain a minimal approach and list only the most useful resources, but if I missed something, contact me and I'll be happy to add new stuff (e.g., I have some resources about OSINT, but I think it's too specific, and I've only done OSINT CTFs once, so I don't know if anyone would be interested).

Besides this, as always...

Thanks for your attention and happy hacking! <3