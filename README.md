# Brute Force Web Server Compromise & Malware Delivery

## Overview
This project documents a cybersecurity incident in which a web server hosting the website *yummyrecipesforme.com* was compromised through a brute force attack. The attacker gained administrative access, modified website source code, and delivered malware to users through a malicious redirect.

## Incident Summary
Customers reported being prompted to download a file when visiting the website. After running the file, users were redirected to a fake website and experienced degraded system performance. The website owner was also unable to access the administrative panel, indicating unauthorized access.

## Technical Analysis
Packet captures collected using **tcpdump** showed the following sequence of events:
- DNS requests resolving *yummyrecipesforme.com*
- HTTP requests used to load the compromised website
- Download of a malicious executable file
- Additional DNS and HTTP requests redirecting users to *greatrecipesforme.com*

Analysis of the website source code revealed injected JavaScript that prompted visitors to download the executable file. The malware redirected users to a fake website containing additional malicious content.

## Attack Type Identified
- **Brute Force Attack**
- The attacker repeatedly attempted default administrative passwords until successful authentication was achieved.
- No controls were in place to prevent repeated login attempts.

## Impact on the Organization
- Website integrity was compromised
- Customers were exposed to malware
- Loss of trust and potential reputational damage
- Administrative access was lost by the website owner

## Remediation Recommendation
To prevent similar attacks, the organization should **limit the number of login attempts** on administrative accounts. Implementing account lockouts and alerting after repeated failed login attempts significantly reduces the risk of brute force attacks and enables faster detection of unauthorized access attempts.

## Skills Demonstrated
- Incident investigation and documentation
- Network traffic analysis (DNS, HTTP)
- Identification of brute force attacks
- Malware delivery analysis
- Web security fundamentals
