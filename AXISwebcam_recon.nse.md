<br />

## Vulnerable Software Description
An [Axis Network Camera](https://www.axis.com/pt-pt) captures and transmits live images directly over an IP network (e.g. LAN/intranet/Internet), enabling users to remotely view and/or manage the camera from a Web browser on any computer.

<br />

## Module Description
Module Author: **r00t-3xp10it & Cleiton Pinheiro**<br />
NSE script to detect if target [ip]:[port][/url] its an AXIS Network Camera transmiting (live).
This script also allow is users to send a fake User-Agent in the tcp packet **<agent=User-Agent-String>**
and also allow is users to input a diferent uri= **[/url]** to be scan, IF none uri= value its inputed, then
this script tests a List of AXIS default **[/url's]** available in our database to brute force the HTML TITLE tag.

<br /> 

## Module Develop Description
[AXISwebcam-recon.nse](https://github.com/r00t-3xp10it/nmap-nse-modules/blob/master/AXISwebcam-recon.nse) scans ports: **'80:81:82:83:84:85:86:92:8080:8081:8082'** and service names: **'http:http-proxy'** in **'open state'**, then it will compare target uri [/url] againts AXISwebcam-recon.nse uri table List  to find a match, if a uri match its found then thsi module will start scanning for target http title to find a match 