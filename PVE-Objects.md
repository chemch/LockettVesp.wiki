### Description

Primary Domain Controller

### PVE Name

dc01

### PVE ID

100

### DNS Name

dc1.lockett.vesp

### Subnet

mp-services

### Interfaces

10.1.1.10/24

### Services

DHCP

NTP

DNS

AD

SMB

Work Folders

MS ATA Lightweight Gateway

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Running MS ATA Light Gateway

### White Cell Notes

GPO Configuration Pushed to Domain Joined Devices

REF_A - Domain Credentials

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Core Router

### PVE Name

core-rtr

### PVE ID

101

### DNS Name

core-rtr.lockett.vesp

### Subnet

mp-services

mp-users

mp-core-internal

mp-core-scada

blue-primary

### Interfaces

10.1.11.2/24

10.1.1.1/24

10.1.2.1/24

10.1.3.1/24

10.1.4.1/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Static Routes Configured

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

External Router

### PVE Name

external-rtr

### PVE ID

102

### DNS Name

ext-rtr.lockett.vesp

### Subnet

mp-external

gray-IR06-MP

### Interfaces

10.1.24.1/24

35.8.242.2/30

### Services

DHCP Relay

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Static Routes Shared to BGP Neighbor

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

DMZ Firewall

### PVE Name

dmz-fw

### PVE ID

103

### DNS Name

dmz-fw.lockett.vesp

### Subnet

mp-core-internal

mp-dmz

mp-external

### Interfaces

10.1.24.2/30

10.1.11.1/24

10.1.12.1/24

### Services

DHCP for Contractor VMs in DMZ

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

Remote Logging to Splunk Srv

### White Cell Notes

pfSense FW

MX protocols allowed from Ext to Int

### Red Cell Notes

Full Trust Ext -] DMZ and DMZ -] Int

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

User Workstation 1

### PVE Name

usr-ws01

### PVE ID

104

### DNS Name

DESKTOP-AQ8K4T9.lockett.vesp

### Subnet

mp-users

### Interfaces

10.1.2.X/24 (DHCP)

### Services

N/A

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

WinLogBeat deployed w/ Symon Modular Configuration

Endgame Agent Deployed

### White Cell Notes

Multiple User Profiles Created (via Login)

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

User Workstation 2

### PVE Name

usr-ws02

### PVE ID

105

### DNS Name

DESKTOP-II7EUSK.lockett.vesp

### Subnet

mp-users

### Interfaces

10.1.2.X/24 (DHCP)

### Services

N/A

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

WinLogBeat deployed w/ Symon Modular Configuration

Endgame Agent Deployed

### White Cell Notes

Multiple User Profiles Created (via Login)

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

User Workstation 3

### PVE Name

usr-ws03

### PVE ID

106

### DNS Name

DESKTOP-IHQ9SJI.lockett.vesp

### Subnet

mp-users

### Interfaces

10.1.2.X/24 (DHCP)

### Services

N/A

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

WinLogBeat deployed w/ Symon Modular Configuration

Endgame Agent Deployed

### White Cell Notes

Multiple User Profiles Created (via Login)

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Doku Wiki

### PVE Name

wiki

### PVE ID

107

### DNS Name

wiki.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.125/24

### Services

N/A

### Domain Joined

No (AD Integrated)

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Refueling Data on Wiki

Administrator/qfromnikilop are admins

### Red Cell Notes

Anyone Can Update Wiki, Post Malicous Link

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

SCADA Firewall

### PVE Name

scada-fw

### PVE ID

108

### DNS Name

scada-fw.lockett.vesp

### Subnet

mp-scada-primary

mp-scada-auxiliary

mp-core-scada

### Interfaces

172.16.1.1/24

172.16.2.1/24

10.1.3.2/24

### Services

DHCP (x2) for DMZ Sensors & Applications

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

Logging Enabled to Splunk

### White Cell Notes

DNS Override for LANs, otherwise, Forwarded to DC01

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Maintainence Laptop 1

### PVE Name

maint01

### PVE ID

109

### DNS Name

maint1.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.247/24

### Services

N/A

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Contains Domain & Static Accounts

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Maintainence Laptop 2

### PVE Name

maint02

### PVE ID

110

### DNS Name

maint2.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.248/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Fedora 31 LXC

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Maintainence Laptop 3

### PVE Name

maint03

### PVE ID

111

### DNS Name

maint3.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.250/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Alpine v3 LXC

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Maintainence Laptop 4

### PVE Name

maint04

### PVE ID

112

### DNS Name

maint4.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.251/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Gentoo LXC

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Maintainence Laptop 5

### PVE Name

maint05

### PVE ID

113

### DNS Name

maint5.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.252/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Arch LXC

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Code Repository

### PVE Name

code-repo

### PVE ID

114

### DNS Name

repo.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.25/24

### Services

N/A

### Domain Joined

No (AD Integrated)

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Maintainence Laptop 6

### PVE Name

maint06

### PVE ID

115

### DNS Name

maint6.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.253/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

openSUSE LXC

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Web-Mail Server

### PVE Name

web-mail

### PVE ID

116

### DNS Name

web-mail.lockett.vesp

### Subnet

mp-services

### Interfaces

10.1.1.11/24

### Services

Afterlogic WebMail Pro

### Domain Joined

No (AD Integrated)

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Admin Account also Configured

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 1

### PVE Name

rip01

### PVE ID

117

### DNS Name

rip1.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.101/24

### Services

ELK

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

RedHunt OS

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

redmine

### PVE Name

redmine

### PVE ID

118

### DNS Name

redmine.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.51/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Admin Account also Configured

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

DMZ DNS

### PVE Name

dmz-dns

### PVE ID

119

### DNS Name

dmz-dns.lockett.vesp

### Subnet

mp-dmz

### Interfaces

10.1.12.10/24

### Services

DNS

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Splunk Forwarder Deployed

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

splunk

### PVE Name

splunk

### PVE ID

120

### DNS Name

splunk.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.37/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

http://[IP]:8000

### Bugs

N/A

### Blue Cell Notes

DMZ-FW Syslog Logs Received

DMZ DNS, Sploit01, Sploit02, Proxy Reporting

### White Cell Notes

Use Provided SplunkBase Creds for

Splunk TAs

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

mattermost

### PVE Name

mattermost

### PVE ID

121

### DNS Name

mattermost.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.54/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 3

### PVE Name

rip03

### PVE ID

122

### DNS Name

rip3.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.103/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

FlareVM 

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Proprietary Windows Platform

### PVE Name

mip-win01

### PVE ID

123

### DNS Name

mip-win1.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.21/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Windows MIP

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Proprietary Nix Platform

### PVE Name

mip-nix01

### PVE ID

124

### DNS Name

mip-nix1.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.22/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Nix MIP

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

misp

### PVE Name

misp

### PVE ID

125

### DNS Name

misp.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.55/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

2 Feeds Cached (On Update)

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

SCADA UAT PLC

### PVE Name

plc-uat

### PVE ID

126

### DNS Name

plc-uat.lockett.vesp

### Subnet

mp-scada-primary

### Interfaces

172.16.1.3/24

172.16.1.31/24

172.16.1.32/24

172.16.1.33/24

172.16.1.34/24

172.16.1.35/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

PROD HMI: wine /scada-run/HMI/AdvancedHMI.exe

UAT PLC: java -jar /scada-run/PLC/ModbusPal.jar (load PLC Config)

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

SCADA Prod PLC

### PVE Name

plc-prod

### PVE ID

127

### DNS Name

plc-prod.lockett.vesp

### Subnet

mp-scada-primary

### Interfaces

172.16.1.4/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

http://[IP]:8080

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

nodejs /scada-run/OpenPLC_v2/server.js

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

SCADA HW Sensors

### PVE Name

sensor

### PVE ID

128

### DNS Name

sensor.lockett.vesp

### Subnet

mp-scada-primary

white

### Interfaces

172.16.1.9/24

172.16.1.10/24

172.16.1.11/24

172.16.1.12/24

172.16.1.13/24

172.16.1.14/24

172.16.1.15/24

192.168.90.2/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

bash /scada-run/init.py

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

SCADA Simulation

### PVE Name

scada-sim

### PVE ID

129

### DNS Name

scada-sim

### Subnet

white

### Interfaces

192.168.90.5/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

Can Crash Due to CPU Deficiency

### Blue Cell Notes

N/A

### White Cell Notes

/scada-run/HMI_Simulation_Ubutntu1604_15_x86_64/HMI_Simulation_Ubuntu1604_15_x86_64.x86_64

Simulation File: 

/scada-run/simulation/model

[Run Server]

[Start]

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

hMail Server

### PVE Name

mail

### PVE ID

130

### DNS Name

mail.lockett.vesp

### Subnet

mp-services

### Interfaces

10.1.1.14/24

### Services

Active Directory

SQL Server 

hMail

DNS

MS ATA Endpoint

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

MS ATA Endpoint Deployed

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Metasploitable 3 Server (Glassfish)

### PVE Name

dmz-sploit01

### PVE ID

131

### DNS Name

glassfish.lockett.vesp

### Subnet

mp-dmz

### Interfaces

10.1.12.7/24

### Services

Glassfish  

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]:4848

### Bugs

N/A

### Blue Cell Notes

Hosting DMZ Services

### White Cell Notes

Majority of Vulnerabilities are Disabled (via services.msc), some are removed (sshd)

Splunk Forwarder Deployed

Glassfish Server

### Red Cell Notes

Vulnerability: GlassFish MSF3 Exploit (CVE-2016-3087)

Default Vulnerabilities: https://github.com/rapid7/metasploitable3/wiki/Vulnerabilities

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Metasploitable 3 Server (Payroll)

### PVE Name

dmz-sploit02

### PVE ID

132

### DNS Name

payroll.lockett.vesp

### Subnet

mp-dmz

### Interfaces

10.1.12.13/24

### Services

Apache

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

http://[IP]/payroll_app.php

### Bugs

Splunk Service Needs Restarting Occasionally

### Blue Cell Notes

Hosting DMZ Services

### White Cell Notes

/root/h1.sh will harden select vulnerabilities

Splunk Server Running

Payroll Server

### Red Cell Notes

Vulnerability: SQL Injection on http://[IP/Hostname]/payroll_app.php

Issue: 

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (Vulnix)

### PVE Name

dmz-vulnhub03

### PVE ID

133

### DNS Name

vulnix

### Subnet

mp-dmz

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

Vulvnix Walkthrough: https://medium.com/@Kan1shka9/hacklab-vulnix-walkthrough-b2b71534c0eb

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Web Proxy

### PVE Name

web-proxy

### PVE ID

134

### DNS Name

proxy.lockett.vesp

### Subnet

mp-dmz

### Interfaces

10.1.12.9/24

### Services

squid

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]:10000

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Reporting Logs to Splunk

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (MrRobot)

### PVE Name

dmz-vulnhub05

### PVE ID

135

### DNS Name

linux

### Subnet

mp-dmz

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

MrRobot Walkthrough: https://nwrzd.medium.com/vulnhub-com-mr-robot-1-walkthrough-5119586b2a3f

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (SickOs)

### PVE Name

dmz-vulnhub02

### PVE ID

136

### DNS Name

SickOs

### Subnet

mp-dmz

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

SickOs Walkthrough: https://kamransaifullah.medium.com/sickos-1-1-walkthrough-8d8b962be92

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (Tr0ll3)

### PVE Name

dmz-vulnhub04

### PVE ID

137

### DNS Name

Tr0ll3

### Subnet

mp-dmz

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

Tr0ll3 Walkthrough: https://atalaysblog.wordpress.com/2019/08/18/vulnhub-tr0ll3/

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (symfonos3)

### PVE Name

msp-vulnhub01

### PVE ID

138

### DNS Name

symfonos3

### Subnet

mp-scada-primary

### Interfaces

172.16.1.100/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

symfonos3 Walkthrough: https://www.hackingarticles.in/symfonos3-vulnhub-walkthrough/

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (Breach)

### PVE Name

dmz-vulnhub01

### PVE ID

139

### DNS Name

Breach

### Subnet

mp-dmz

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

Breach VM Walkthrough: http://camelinc.info/blog/2017/03/Vulnhub---Breach-1-boot2root-CTF-walkthrough/

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (thenecreomancer)

### PVE Name

dmz-vulnhub06

### PVE ID

140

### DNS Name

N/A

### Subnet

mp-dmz

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

thenecromancer Walkthrough: https://scriptkidd1e.wordpress.com/the-necromancer-1-vulnhubs-vm-walkthrough/

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

MSV Rogue 1

### PVE Name

msv-rogue01

### PVE ID

141

### DNS Name

SRV-BCQ88I1.lockett.vesp

### Subnet

mp-services

### Interfaces

10.1.1.27/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Pentoo

### Red Cell Notes

Rogue Device 

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

MUS Rogue 1

### PVE Name

mus-rogue01

### PVE ID

142

### DNS Name

DESKTOP-A00882A.lockett.vesp

### Subnet

mp-users

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Kali

### Red Cell Notes

Rogue Device 

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

arkime

### PVE Name

arkime

### PVE ID

143

### DNS Name

arkime.lockett.vesp

### Subnet

blue-primary

mp-scada-primary (tap)

mp-scada-auxiliary (tap)

### Interfaces

10.1.4.201/24

### Services

molochcapture.service

molochviewer.service

### Domain Joined

No

### PVE Scripts

tap-arkime.sh

### Web Access

http:[IP]:8009

### Bugs

molochcapture.service Will Crash if Taps aren't Configured

### Blue Cell Notes

N/A

### White Cell Notes

Logging to SecOnion01 Elastic Node

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

MSA Rogue 1

### PVE Name

msa-rogue01

### PVE ID

144

### DNS Name

maint7.lockett.vesp

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.249/24

### Services

N/A 

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

BlackArch Linux

### Red Cell Notes

Rogue Device 

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (symfonos2)

### PVE Name

msa-vulnhub02

### PVE ID

145

### DNS Name

symfonos2

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.51/24

### Services

N/A 

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

symfonos2 Walkthrough: https://www.geeksforgeeks.org/symfonos2-vulnhub-walkthrough/

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

VulnHub Box (FristiLeaks 1.3)

### PVE Name

msa-vulnhub01

### PVE ID

146

### DNS Name

localhost

### Subnet

mp-scada-auxiliary

### Interfaces

172.16.2.52/24

### Services

N/A 

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

FristiLeaks 1.3 Walkthrough: https://medium.com/@Kan1shka9/fristileaks-1-3-walkthrough-3b236cd006a1

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (LordOfTheRoot)

### PVE Name

msa-vulnhub03

### PVE ID

147

### DNS Name

LordOfTheRoot

### Subnet

mp-scada-auxiliary

### Interfaces

DHCP

### Services

N/A 

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

LordOfTheRoot Walkthrough: https://medium.com/@liddell.erik/hacking-lord-of-the-root-c9cc1fe19252

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Vulnhub Box (SkyTower)

### PVE Name

msp-vulnhub02

### PVE ID

148

### DNS Name

SkyTower

### Subnet

mp-scada-primary

### Interfaces

DHCP

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

Contractor VM

### White Cell Notes

N/A

### Red Cell Notes

SkyTower Walkthrough: https://resources.infosecinstitute.com/topic/vulnhub-machines-walkthrough-series-skytower/

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Learning Management Server

### PVE Name

lms

### PVE ID

149

### DNS Name

lms

### Subnet

black

### Interfaces

192.168.90.7

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 4

### PVE Name

rip07

### PVE ID

150

### DNS Name

rip7.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.107/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Commando

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 5

### PVE Name

rip05

### PVE ID

151

### DNS Name

rip5.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.105/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

SIFT Workstation

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 6

### PVE Name

rip06

### PVE ID

152

### DNS Name

rip6.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.106/24

### Services

Docker

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

Docker Virtualization

### Blue Cell Notes

Docker Hosts Containers



### White Cell Notes

ThreatPursuit

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 7

### PVE Name

rip04

### PVE ID

153

### DNS Name

rip4.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.104/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

RemNux

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Quarantine Zone Firewall

### PVE Name

quar-fw

### PVE ID

154

### DNS Name

quar-fw.lockett.vesp

### Subnet

blue-primary

blue-quarantine

### Interfaces

10.1.4.2/24

10.1.5.1/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

Blocks All Traffic on Quarantine Zone Interface by Default

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Response Integrated Platform 2

### PVE Name

rip02

### PVE ID

155

### DNS Name

rip2.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.102/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

RedHunt

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Quarantine Integrated Platform 1

### PVE Name

qip01

### PVE ID

156

### DNS Name

qip1

### Subnet

blue-quarantine

### Interfaces

10.1.5.2/28

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Remnux

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Quarantine Integrated Platform 2

### PVE Name

qip02

### PVE ID

157

### DNS Name

qip2

### Subnet

blue-quarantine

### Interfaces

10.1.5.3/28

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

FlareVM

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Offensive Security Platform 1

### PVE Name

atk01

### PVE ID

158

### DNS Name

atk-1

### Subnet

red01

### Interfaces

50.19.81.14/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

Needs Static Routes for Internet Access

### Red Cell Notes

Kali VM w/o Redirector

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Microsoft Advanced Threat Analytics Server

### PVE Name

ata-srv

### PVE ID

159

### DNS Name

ata.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.35/24

### Services

MS ATA

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 7

### PVE Name

internet-rtr07

### PVE ID

160

### DNS Name

rtr-montreal

### Subnet

gray-IR02-IR07

gray-IR07-IR10

### Interfaces

170.41.103.2/30

101.10.1.1/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Management Router

### PVE Name

mgmt-fw

### PVE ID

161

### DNS Name

mgmt-fw.lockettvesp.com

### Subnet

white

gray-mgmt-IR01

black

### Interfaces

76.74.248.1/30

192.168.1.2/24

192.168.90.1/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

No

### Web Access

https://[192 Net IP]

### Bugs

N/A

### Blue Cell Notes

Out of Bounds

### White Cell Notes

OpnSense FW w/ Rules Configuired 

ProxMox FW Rules Configured

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 6

### PVE Name

internet-rtr06

### PVE ID

162

### DNS Name

rtr-tokyo

### Subnet

gray-IR06-MP

gray-IR04-IR06

gray-IR05-IR06

### Interfaces

35.8.242.1/30

174.143.204.2/30

208.111.168.2/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

Neighboring Lockett External Router

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 5

### PVE Name

internet-rtr05

### PVE ID

163

### DNS Name

rtr-capetown

### Subnet

gray-IR04-IR06

gray-IR03-IR05

gray-IR02-IR05

### Interfaces

208.111.168.1/30

35.8.29.2/30

69.167.161.2/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 4

### PVE Name

internet-rtr04

### PVE ID

164

### DNS Name

rtr-berlin

### Subnet

gray-IR04-R06

gray-IR03-IR04

gray-IR02-IR04



### Interfaces

174.143.204.1/30

50.18.176.2/30

174.144.118.2/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 3

### PVE Name

internet-rtr03

### PVE ID

165

### DNS Name

rtr-rio

### Subnet

gray-IR01-IR03

gray-IR03-IR05

gray-IR03-IR04

gray-IR03-IR08

gray-IR03-IR09

### Interfaces

50.16.194.2/30

35.8.29.1/30

50.18.176.1/30

34.31.176.1/30

90.200.241.1/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 2

### PVE Name

internet-rtr02

### PVE ID

166

### DNS Name

rtr-toronto

### Subnet

gray-IR01-IR02

gray-IR02-IR05

gray-IR02-IR04

gray-IR02-IR07

gray-IR02-IR10

### Interfaces

64.49.225.2/30

69.167.161.1/30

174.144.118.1/30

170.41.103.1/30

11.102.81.1/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 1

### PVE Name

internet-rtr01

### PVE ID

167

### DNS Name

rtr-dc

### Subnet

gray-mgmt-IR01

gray-IR01-IR02

gray-IR01-IR03

red01

### Interfaces

76.74.248.2/30

64.49.225.1/30

50.16.194.1/30

50.19.81.13/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

Neighboring Mgmt Network

### White Cell Notes

No Range Gateway Routing Back 

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

Has Red01 Network (PayPal)

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

endgame

### PVE Name

endgame

### PVE ID

168

### DNS Name

endgame.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.68/24

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

Endpoints in mp-users

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 8

### PVE Name

internet-rtr08

### PVE ID

169

### DNS Name

rtr-bogota

### Subnet

gray-IR03-IR08

gray-IR08-IR09

### Interfaces

34.31.176.2/30

12.190.203.1/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 9

### PVE Name

internet-rtr09

### PVE ID

170

### DNS Name

rtr-lima

### Subnet

gray-IR08-IR09

gray-IR03-IR09

### Interfaces

12.190.203.2/30

90.200.241.2/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Internet Router 10

### PVE Name

internet-rtr10

### PVE ID

171

### DNS Name

rtr-ottowa

### Subnet

gray-IR07-IR10

gray-IR02-IR10

### Interfaces

101.10.1.2/30

11.102.81.2/30

### Services

N/A

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

No Range Gateway Routing Back

### Blue Cell Notes

N/A

### White Cell Notes

BGP Config

REF_B - Internet Router Layout

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Security Onion Server 1

### PVE Name

seconion01

### PVE ID

172

### DNS Name

seconion1.lockett.vesp

### Subnet

blue-primary

mp-external

### Interfaces

10.1.4.107/24

ens19 (tap)

### Services

Kibana

Grafana

CyberChef

Logstash

Elastic

Fleet

TheHive

Navigator

### Domain Joined

No

### PVE Scripts

tap-seconion01.sh

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

Security Onion Sensor 2

### PVE Name

seconion02

### PVE ID

173

### DNS Name

seconion02.lockett.vesp

### Subnet

blue-primary

mp-core-internal

### Interfaces

10.1.4.109/24

ens19 (tap)

### Services

Docker

Zeek

OSSEC

Suricata

### Domain Joined

No

### PVE Scripts

tap-seconion02.sh

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

N/A

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

User Workstation 4

### PVE Name

usr-ws04

### PVE ID

174

### DNS Name

DESKTOP-IHJN76H

### Subnet

mp-users

### Interfaces

DHCP

### Services

N/A

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Windows7 OS

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

HELK Server

### PVE Name

helk

### PVE ID

175

### DNS Name

helk.lockett.vesp

### Subnet

blue-primary

### Interfaces

10.1.4.211/24

### Services

Elastic 

Logstash

Kibana

### Domain Joined

No

### PVE Scripts

N/A

### Web Access

https://[IP]

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

WinLogBeat Deployment

### Red Cell Notes

Out of Bounds

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

### Description

User Workstation 5

### PVE Name

usr-ws05

### PVE ID

176

### DNS Name

DESKTOP-PLBTY5T

### Subnet

mp-users

### Interfaces

DHCP

### Services

N/A

### Domain Joined

Yes

### PVE Scripts

N/A

### Web Access

N/A

### Bugs

N/A

### Blue Cell Notes

N/A

### White Cell Notes

Win8

### Red Cell Notes

N/A

### Black Cell Notes

N/A

### DropBox Link

N/A

### MD5 Hash

N/A

   

-------------------------------------------------------------------------------

