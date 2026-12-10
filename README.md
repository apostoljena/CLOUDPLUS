https://account.network-auth.com/account/account_login


SAMPLES: Bit length - IP Adressing
servers with 10.0.0.0/8 
with 350 technicians

C - Convert		350 = 9bits
S - Subtract		/32 - 9 = /23
I - Itusok sa 0		3rd Octet, 2i

Network 10.0.2.0 /23
First IP (Panganay)	10.0.2.1/23
Last IP: (Bunso)	10.0.3.255/23
Not Network 10.0.4.0/?

-----------------
Sample 2: Configure a Network for AWS.com with 10.0.0.0/8
with 1500 AI agents

C	1500 = 11bits
S	/32 - 11 = /21
I	3rd octet, 8i

Network 10.0.8.0/21
First IP: 10.0.8.1/21
Last IP: 10.0.15.255/21
Not network: 10.0.16.0/?

-----------------

Sample 3: Design for Pax Silica with 10.0.0.0/8
with 980technicians

C	980 technicians = 10bits
S	/32 - 10 = /22
I	3rd, 4i

Network 10.0.4.0/22
First Usable 10.0.4.1/22
Last Usable 10.0.7.255/22
Not network 10.0.8.0/?

----------------
Sample 4: Configure Accenture.com for their Agent AI Soc Analyst
with 10.0.0.0/8 , 50 agents

C	50 agents = 6bits
S	/32 - 6bits = /26
I	4th, 64i

Network	10.0.0.64/26
First Usable: 10.0.0.65/26
Last Usable: 10.0.0.127/26
Not network: 10.0.0.128/?



------------
Configure in Corebaba usign below
 
Sample 2: Configure a Network for AWS.com with 10.0.0.0/8
with 1500 AI agents

C	1500 = 11bits
S	/32 - 11 = /21
I	3rd octet, 8i

Network 10.0.8.0/21
First IP: 10.0.8.1/21
Last IP: 10.0.15.255/21
Not network: 10.0.16.0/?




config t
vlan 67
 name AWS.com
 exit
Int vlan 67
 no shut
 ip add 10.0.8.1 255.255.248.0
ip dhcp excluded-add 10.0.8.1 10.0.8.20
ip dhcp pool AWS.com
 network 10.0.8.0 255.255.248.0
 default-router 10.0.8.1
 domain-name AWS.com
 dns-server 10.21.1.10
 Int Fa 0/7
  swi Voice vlan 67
  do sh ip dhcp binding
