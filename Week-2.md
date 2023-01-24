## Activity 2.1

Okay this was hard because I'm not used to scripting, as I took that class sophomore year and haven't scripted anything since then. However, the internet is a wonderful resource :P and made this not that difficult. 

Here are the two scripts I wrote for this assignment:

[ipsweep.bash](https://github.com/nicholaslamon/SEC335/blob/main/ipsweep.bash)

This script pings a list of hosts as designated in the script and then outputs the results to a target file.

![image](https://user-images.githubusercontent.com/70776282/214175862-e8f4c9de-0096-42a8-8966-efcb6ccdab57.png)

[nmapsweep.bash](https://github.com/nicholaslamon/SEC335/blob/main/nmapsweep.bash)

This script runs a nmap scan on a range of IP addresses and outputs the results to a target file.

![image](https://user-images.githubusercontent.com/70776282/214175908-e4b49255-835b-445e-b7ec-4e64ee336c64.png)

## Lab 2.1

This lab focused on using nmap for some basic port scanning. Just recognizing how nmap works, what order it scans ports in, and how to understand the output.

![image](https://user-images.githubusercontent.com/70776282/214180306-7e1843b4-ecf9-4f58-8f2b-aa43fc567a95.png)

Copied a quick script that does some basic port scanning, which is [here](https://github.com/nicholaslamon/SEC335/blob/main/portscanner.bash).

## Lab 2.2

This lab is a continuation of lab 2.1, where we are working with port scanning of a Windows 10 machine from our Kali box.

Useful things to know:

Windows uses port 3389/tcp for RDP connections.

![image](https://user-images.githubusercontent.com/70776282/214441452-9d13f015-62bb-45be-bfae-603971bf3365.png)

### Useful NMAP args

* `-p` -- designate port/port range(-pX-Y).
* `-sV` -- shows the OS version of the box you are scanning.
* `-sC` -- shows the script scanning information
* `-A` -- shows way too much information about everything.
* `--traceroute` -- traces the route to the machine and displays it.