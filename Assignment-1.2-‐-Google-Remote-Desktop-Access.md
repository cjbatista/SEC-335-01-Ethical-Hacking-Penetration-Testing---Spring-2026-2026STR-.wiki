Setting Up Google Remote Desktop

1) On your Kali machine, start Google Chrome:


2) Login: You are welcome to use your Champlain account or any other google account.


3) Still on your Kali machine (and Google Browser), go to [https://remotedesktop.google.com/headlessLinks to an external site.](https://remotedesktop.google.com/headless), Download .deb file for debian (still on your Kali machine)

4) Before continuing with rest of the step, make sure to run: apt-get update
We will install the remote desktop installation file for debian with:

5) Next -> Authorize 

6) On your Kali machine, run the Debian command where .deb file (from step 3) was downloaded (not root here):

6) Set your PIN

7) Your new VM should appear in Remote Access Tab of Chrome browser:

8) Log out of your Kali VM in proxmox (it won't work otherwise) 

9)  Now, on your host machine (NOT Kali) log into the Google account you set up the remote desktop on.

10) Visit remotedesktop.google.com/access, and connect to your Kali


Deliverable-1

Provide a screenshot similar to the one below that shows your access (to Kali VM) through remotedesktop.google.com: