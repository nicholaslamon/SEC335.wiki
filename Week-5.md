## Assignment 5-1

This was about breaking into kali in a single user mode to reset the root pw. Its pretty easy, all you do is restart the machine and when prompted to boot into Kali, hit "e" instead of enter.

Once there, look for the line that says linux and append it to have `single init=/bin/bash`. Then use `shift + x` to save and exit the config.  This will boot into the machine in a single sign on with root and then you can change the root pw.

![image](https://user-images.githubusercontent.com/70776282/219975730-a67ad790-61e0-4965-9ced-b3ad298ec930.png)

## Lab 5-1

![image](https://user-images.githubusercontent.com/70776282/219977632-0b51eea8-135f-44d9-9ac7-5c9fb041c496.png)

### CEWL

CeWL parses a webpage and grabs individual words on it and puts them into a wordlist. There are a bunch of options for it so I recommend checking out the documentation for it for more info. I used it to grab individual bios for different LOTR characters, and then parsed those down to 5-6 words.

### RSMANGLER

This tool is cool but sorta overwhelming (as denoted by the screenshot above). It mangles text into formats that are commonly seen as passwords. Again, check the documentation to see how mnany options there are, however the options REMOVE mangling methods, so in my case I used:

![image](https://user-images.githubusercontent.com/70776282/219980108-df49e80e-db6b-47cf-b9cc-45eb1cf79d69.png)

From 5 words, that created a wordlist of 1600-ish words.

I then ran that through hydra to bruteforce my way into a webserver :)

![image](https://user-images.githubusercontent.com/70776282/219980161-398ba0f4-955a-4a3c-9ef4-6b4a200fb338.png)
