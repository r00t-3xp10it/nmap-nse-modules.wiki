
## Vulnerable Software

Vendor: [AXIS Network Camera](https://www.axis.com/pt-pt)<br />
Nse Script: [AXISwebcam-recon.nse](https://github.com/r00t-3xp10it/nmap-nse-modules/blob/master/AXISwebcam-recon.nse)<br />
Module Author(s): **r00t-3xp10it & Cleiton Pinheiro**<br />

<br />

## Vendor Description

An [Axis Network Camera](https://www.axis.com/pt-pt) captures and transmits live images directly over an IP network (e.g. LAN/intranet/Internet), enabling users to remotely view and/or manage the camera from a Web browser on any computer, while certain users secure there camera access (login) we can still find a huge amont of webcams without authentication access that we can easy access remotely. 

<br />

## Nse Script Description
NSE script to detect if target [ip]:[port][/url] its an AXIS Network Camera transmiting (live).
This script also allow is users to send a fake User-Agent in the tcp packet **<agent=User-Agent-String>**
and also allow is users to input a diferent uri= **[/url]** to be scan, IF none uri= value its inputed, then
this script tests a List of AXIS default **[/url's]** available in our database to brute force the HTML TITLE tag.
'Remark: This nse script will NOT execute againts webcams found that require authentication logins'

<br /> 

## Module Develop Description
[AXISwebcam-recon.nse](https://github.com/r00t-3xp10it/nmap-nse-modules/blob/master/AXISwebcam-recon.nse) scans ports: **'80:81:82:83:84:85:86:92:8080:8081:8082'** and service names: **'http:http-proxy'** in **'open state'**, then it will compare target uri [/url] againts AXISwebcam-recon.nse uri table List  to find a match, if a uri match its found then this module will start scanning for target **'http title'** to find a match and displays the **'remote Camera url access link'**.

<br />

## Install AXISwebcam-recon.nse
```
wget https://raw.githubusercontent.com/r00t-3xp10it/nmap-nse-modules/master/AXISwebcam-recon.nse
sudo cp AXISwebcam-recon.nse /usr/share/nmap/scripts/AXISwebcam-recon.nse
sudo nmap --script-updatedb
```

<br />

## AXISwebcam-recon.nse Syntax Examples
```
sudo nmap --script-help AXISwebcam-recon.nse
sudo nmap -sV -Pn -p 80-86,8080-8082 --open --script AXISwebcam-recon.nse 216.99.115.136
sudo nmap -sV -Pn -p 80-86,8080-8082 --open --script AXISwebcam-recon.nse --script-args "uri=/view/viewer_index.shtml" 217.78.137.43
sudo nmap -sS -Pn -p 80-86,8080-8082 --open --script AXISwebcam-recon.nse --script-args "agent=Mozilla/5.0 (compatible; EvilMonkey)" 80.32.204.149
sudo nmap -sS -Pn -p 80-86,8080-8082 --open --script AXISwebcam-recon.nse --script-args "agent=Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10.5; en-US; rv:1.9.1b3) Gecko/20090305 Firefox/3.1b3 GTB5,uri=/test/fake.html" 194.150.15.187
```
**Advanced searchs**
```
## TEST Brute Force HTTP TITLE UN-SUCCESSFULL
sudo nmap -sV -Pn -p 80-86,92,8080-8082 --open --script=AXISwebcam-recon.nse --script-args uri=/ 175.184.249.242

## TEST AGAINTS MULTIPLE TARGETS
sudo nmap -sV -Pn -p 80-86,92,8080-8082 --open --script=banner.nse,AXISwebcam-recon.nse 216.99.115.136 217.78.137.43 50.93.227.204 194.150.15.187

## WAN SEARCH MODEM LOGINS (just show-off | AXISwebcam-recon.nse does not search this kind of logins by default)
sudo nmap -sV -Pn -p 80-86,92,8080-8082 --open --script=AXISwebcam-recon.nse --script-args uri=/ 177.185.169.143

## RANDOM WAN SEARCH + SYN ACK + DECOY IP ADDR (IDS Evasion)
sudo nmap -sS -v -Pn -n -T5 -iR 700 -p 8080-8086 --open --script=http-headers.nse,AXISwebcam-recon.nse -D 65.49.82.3 -oN webcam_reports.txt
```

<br />

## Screenshots

**Auth login found**
![auth1](https://user-images.githubusercontent.com/23490060/64055327-4d4fc480-cb7b-11e9-9ec3-8b1a50de5e9c.png)
![auth2](https://user-images.githubusercontent.com/23490060/64054852-8e92a500-cb78-11e9-8abe-38a35ee81138.png)

**Running againts multiple targets (auth target also in host table)**
![auth444](https://user-images.githubusercontent.com/23490060/64055380-90aa3300-cb7b-11e9-8b38-9d24d7a4703a.png)
**AXISwebcam-recon.nse will NOT execute againts auth hosts, but it will execute againts all the other hosts found like the above screenshots comproves.**
![auth4](https://user-images.githubusercontent.com/23490060/64054858-93efef80-cb78-11e9-9df3-02dfa79e6563.png)

![auth5](https://user-images.githubusercontent.com/23490060/64055050-b20a1f80-cb79-11e9-9cba-720bbdeb3853.png)

![auth6](https://i.imgur.com/XVvhkLT.png)

**Brute Force HTTP TITLE UN-SUCCESSFULL**
![auth7](https://i.imgur.com/TreemCI.png)


<br />

## Video Tutorial
https://youtu.be/kbl-wdGSFJY

<br />

## Referencies:
[1] [Nmap - nsedoc](https://nmap.org/nsedoc/lib/http.html)<br />
[2] [r00t-3xp10it - nmap-nse-modules](https://github.com/r00t-3xp10it/nmap-nse-modules)<br />
[3] [r00t-3xp10it - hacking-material-books](https://github.com/r00t-3xp10it/hacking-material-books/tree/master/nmap-NSE)<br />
[4] [Google yourself to unprotected webcams](http://members.upc.nl/a.horlings/doc-google.html)<br />

<br />

**AXISwebcam-recon.nse its a collaborative project between r00t-3xp10it & Cleiton Pinheiro**