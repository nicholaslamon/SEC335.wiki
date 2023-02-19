## Assignment 5-1

This was about breaking into kali in a single user mode to reset the root pw. Its pretty easy, all you do is restart the machine and when prompted to boot into Kali, hit "e" instead of enter.

Once there, look for the line that says linux and append it to have `single init=/bin/bash`. Then use `shift + x` to save and exit the config.  This will boot into the machine in a single sign on with root and then you can change the root pw.

![image](https://user-images.githubusercontent.com/70776282/219975730-a67ad790-61e0-4965-9ced-b3ad298ec930.png)

## Lab 5-1

![image](https://user-images.githubusercontent.com/70776282/219977632-0b51eea8-135f-44d9-9ac7-5c9fb041c496.png)
