Welcome to the CybermentorEpisode1 wiki!

Some useful urls

Juice Shop:
https://github.com/bkimminich/juice-s...
https://bkimminich.gitbooks.io/pwning...

OWASP Testing Guides: 
https://www.owasp.org/images/1/19/OTG...
https://github.com/tanprathan/OWASP-T...

Bug Bounties: 
https://bugcrowd.com/
https://hackerone.com/
https://www.synack.com/red-team/
https://www.guru99.com/bug-bounty-pro...

Education: 
https://www.elearnsecurity.com/course...
https://portswigger.net/web-security
https://www.giac.org/certification/we...
https://www.amazon.com/Web-Applicatio...


1. Reconnaissance 2 Scanning and Enumeration 3. Gaining access 4. Maintaining access 5. Covering tracks

1. Recon ( Passive and active recon)
   Passive Recon:
          1. Target Validation (WHOIS , nslookup , dnsrecon)
          2. Finding Sub domains ( nmap-active scanning, sublist3r, crt.sh, Google Fu, Dig, Bluto)
          3. Finger printing ( which is kind of active scanning - Nmap, wappalyzer, whatweb,Builtwith, Netcat)
          4. Databreaches ( HaveIBeenPwned)

**securityheaders.com is where we can find the low hanging fruit bugs and get to know the security level of the application.
**We can add advanced scope like ( .*/.irobot/.com) in burp suite
**weleakinfo.com ( used to get user name and passwords of users)
**hunter.io ( get user name info and credentails)
**Nikto ( it is vulnerability scanner which gives SSL info and headers information)
**nmap (nmap -p80,443 -A -T4 ipaddress)