<p align="center">
  <mark><b>Range: Avenford Intelligence (Hard) - Avenford Intelligence</b></mark>
</p>

<img width="1003" height="758" alt="image" src="https://github.com/user-attachments/assets/7ba04f8e-bcb6-4d35-8cb8-c49bdd890d19" />



#### Host Files (add to /etc/hosts on your VM)
```
10.0.1.10 DC01.EXT.AVENFORD.HSM ext.avenford.hsm DC01.EXT
10.0.1.5  DC01.avenford.hsm avenford.hsm DC01
10.0.3.5  FIN-DC01.finance.avenford.hsm finance.avenford.hsm FIN-DC01

10.0.1.9 IT-WKST
10.0.1.4 SQL-PROD01.AVENFORD.HSM
10.0.1.6 BACKUP-SQL01.EXT.AVENFORD.HSM
10.0.1.7 DEV-WKST.EXT.AVENFORD.HSM
10.0.1.8 HELPDESK-WKST.AVENFORD.HSM

```


Start By using Nmap 
```
nmap -sVC -Pn -vv -oN nmap 10.0.0.4
```

Out Put Shown 

```
PORT     STATE SERVICE REASON         VERSION
22/tcp   open  ssh     syn-ack ttl 63 OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    syn-ack ttl 63 nginx 1.28.3 (Ubuntu)
|_http-title: Did not follow redirect to http://avenford-intelligence.hsm/
|_http-server-header: nginx/1.28.3 (Ubuntu)
| http-methods:
|_  Supported Methods: GET HEAD POST OPTIONS
5000/tcp open  http    syn-ack ttl 63 Werkzeug httpd 3.1.8 (Python 3.14.4)
| http-methods:
|_  Supported Methods: GET HEAD OPTIONS
|_http-title: AVEN \xC2\xB7 Avenford Intelligence
|_http-server-header: Werkzeug/3.1.8 Python/3.14.4
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Read data files from: /usr/share/nmap
Service detection performed. Please report any incorrect results at https://nmap.org/submit/ 

```


2- let's access web  http://10.0.0.4:5000/ 

![screenshot](screenshots/Pasted%20image%2020261124022109.png)

After many tests, I found a token to use  


![screenshot](screenshots/Pasted%20image%2020261124022207.png)

so I found a way to execute commands 

![screenshot](screenshots/Pasted%20image%2020261124022304.png)


let's try to capture request of ping 


![screenshot](screenshots/Pasted%20image%2020261124022406.png)


![screenshot](screenshots/Pasted%20image%2020261124022434.png)

and we receive a connection back  

![screenshot](screenshots/Pasted%20image%2020261124022501.png)

so let's try to get reverse shell

	first i create reverse shell file 

![screenshot](screenshots/Pasted%20image%2020261124022542.png)


Start a Python3 HTTP server and let's upload the file  to web 

![screenshot](screenshots/Pasted%20image%2020261124022636.png)

make the shell executable through `chmod +x shell.sh ` and execute it 

![screenshot](screenshots/Pasted%20image%2020261124022717.png)

We Got Shell 

![screenshot](screenshots/Pasted%20image%2020261124022751.png)

There's a python3 binary I can use to become root 

![screenshot](screenshots/Pasted%20image%2020261124022922.png)


Now we can be root 

![screenshot](screenshots/Pasted%20image%2020261124023114.png)

i will try to copy /bin/bash to become root 

![screenshot](screenshots/Pasted%20image%2020261124023408.png)

we are now root &  got the first flag 

![screenshot](screenshots/Pasted%20image%2020261124023508.png)


i will try to crack the password for the user m.wallace

![screenshot](screenshots/Pasted%20image%2020261124023608.png)

we successfully cracked it 

![screenshot](screenshots/Pasted%20image%2020261124023955.png)


before we pivot i will add my ssh key to authorized_keys for better shell 

![screenshot](screenshots/Pasted%20image%2020261124025304.png)

then i can login  through ssh 

![screenshot](screenshots/Pasted%20image%2020261124025336.png)

3 - Pivoting 

![screenshot](screenshots/Pasted%20image%2020261124030852.png)
![screenshot](screenshots/Pasted%20image%2020261124030905.png)
![screenshot](screenshots/Pasted%20image%2020261124030919.png)



==INTERNAL NETWORK== 

 we can authenticate with the user m.wallace

![screenshot](screenshots/Pasted%20image%2020261124032325.png)


try to see if the user has any writable shares or paths 

![screenshot](screenshots/Pasted%20image%2020261124033037.png)

i will get bloodhound as well since im here 

![screenshot](screenshots/Pasted%20image%2020261124033208.png)

so let's try to enumerate winrm across target  and we are admin on IT-WKST

![screenshot](screenshots/Pasted%20image%2020261124082508.png)

5- Authenticate with evil-winrm

![screenshot](screenshots/Pasted%20image%2020261124082722.png)

after login try to look for whoami /all and we found interesting things 

![screenshot](screenshots/Pasted%20image%2020261124083243.png)

- reg save HKLM\SYSTEM  C:\ProgramData\SYSTEM
- reg save HKLM\SAM    C:\ProgramData\SAM
- reg save HKLM\SECURITY C:\ProgramData\SECURITY


after getting sam , system and Security let's try to dump them by using secret dump

![screenshot](screenshots/Pasted%20image%2020261124084017.png)


*I will try to add user to remote desktop*
![screenshot](screenshots/Pasted%20image%2020261124085754.png)

then 

![screenshot](screenshots/Pasted%20image%2020261124085823.png)

so we can access RDP
![screenshot](screenshots/Pasted%20image%2020261124085905.png)
![screenshot](screenshots/Pasted%20image%2020261124092826.png)

we find SSMS on the desktop
**SQL Server Management Studio (SSMS)** is  a software application from Microsoft used to configure, manage, administer, and develop SQL Server and related SQL platforms It combines graphical tools with script editors for database administrators, developers, and data analysts

![screenshot](screenshots/Pasted%20image%2020261124090352.png)



![screenshot](screenshots/Pasted%20image%2020261124090133.png)


i will try  to get  SSMS password , i found this repo https://github.com/zcgonvh/SSMSPwd

let's clone it First

![screenshot](screenshots/Pasted%20image%2020261130061233.png)


Then Upload It 

![screenshot](screenshots/Pasted%20image%2020261130062159.png)


Next we can compile it as 
```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /out:SSMSPwd.exe SSMSPwd.cs
```


![screenshot](screenshots/Pasted%20image%2020261130062355.png)

![screenshot](screenshots/Pasted%20image%2020261130063555.png)

**SSMS :** Passwords are stored in **Windows Credential Manager** (under **Windows Credentials**), while connection settings reside under `C:\Users\%username%\AppData\Roaming\Microsoft\SQL Server Management Studio 

![screenshot](screenshots/Pasted%20image%2020261130063936.png)

-f its `C:\Users\%username%\AppData\Roaming\Microsoft\SQL Server Management Studio\14.0\SqlStudio.bin
-p path of SSMS installation "C:\Program Files (x86)\Microsoft SQL Server\140\Tools\Binn\ManagementStudio"

i will try to use it 
	`.\SSMSPwd.exe -f "C:\Users\m.wallace\AppData\Roaming\Microsoft\SQL Server Management Studio\14.0\SqlStudio.bin" -p "C:\Program Files (x86)\Microsoft SQL Server\140\Tools\Binn\ManagementStudio"`

![screenshot](screenshots/Pasted%20image%2020261130062958.png)

this is field to work with winrm i will try to use the same way with rdp  Session  

![screenshot](screenshots/Pasted%20image%2020261130063108.png)


## SQL-PROD01.AVENFORD.HSM 10.0.1.4

confirming creds work on 10.0.1.4

![screenshot](screenshots/Pasted%20image%2020261130065054.png)

authenticate using mssqlclient  

![screenshot](screenshots/Pasted%20image%2020261130065315.png)

Enumerate Links 

![screenshot](screenshots/Pasted%20image%2020261130065448.png)

use_link "BACKUP-SQL01"

enable_xp_cmdshell

Exec xp_cmdshell 'whoami' As we can see, we are svc_sqlbackup.

![screenshot](screenshots/Pasted%20image%2020261130065644.png)


==🔴Getting Reverse Shell on BACKUP-SQL01== 

i will use https://www.revshells.com/ 

![screenshot](screenshots/Pasted%20image%2020261130065925.png)


![screenshot](screenshots/Pasted%20image%2020261130065947.png)

Now we got reverse shell back to our machine 

![screenshot](screenshots/Pasted%20image%2020261130070011.png)

Found shares

![screenshot](screenshots/Pasted%20image%2020261130070132.png)

![screenshot](screenshots/Pasted%20image%2020261130070348.png)


I tried the IT share first, but it seems empty or I don't have rights

so in Reports Dir we found two PDFs let's move them to our machine and try to read them 

 i will start  smb server 

![screenshot](screenshots/Pasted%20image%2020261130070545.png)

then 

![screenshot](screenshots/Pasted%20image%2020261130070620.png)

now we can copy the PDF to our machine 

![screenshot](screenshots/Pasted%20image%2020261130070803.png)


![screenshot](screenshots/Pasted%20image%2020261130070748.png)

try to open Avenford_EXT_Penetration_Test_Report.pdf but it can't be opened; it needs a password 
![screenshot](screenshots/Pasted%20image%2020261124103956.png)

==🟠Cracking PDF password== 


![screenshot](screenshots/Pasted%20image%2020261124103925.png)


**Redshift Security Penetration Test Report (`AV-EXT-2026-001`, v1.3)** for the **Avenford EXT** child domain (`ext.avenford.hsm`):
Overview & Assessment Basis

![screenshot](screenshots/Pasted%20image%2020261130071735.png)


![screenshot](screenshots/Pasted%20image%2020261130072203.png)

svc_sqlbackup has SeImpersonatePrivilege 

==🔴Credentials Found in History==

```
cat "C:\Users\svc_sqlbackup\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt"
```


![screenshot](screenshots/Pasted%20image%2020261130071558.png)

Copy RunasCs.exe

![screenshot](screenshots/Pasted%20image%2020261130072716.png)

![screenshot](screenshots/Pasted%20image%2020261130073309.png)

after using --logon-type 5 we can see there is SeImpersonatePrivilege 

![screenshot](screenshots/Pasted%20image%2020261130073521.png)


Why Logon Type 5 Made the Difference

Service logon context (SeServiceLogonRight): Accounts used by Windows services or backup/service tasks are typically granted Log on as a service. When a session is created with logon type 5 (Service), Windows builds a service logon token that includes service-context privileges such as SeImpersonatePrivilege (and often SeAssignPrimaryTokenPrivilege), whereas interactive or standard/limited logons in that environment did not surface it.

Privilege filtering / restricted tokens: In earlier output, Windows noted a limited logon (Logon for user 'svc_sqlbackup' is limited) and lacked SeImpersonatePrivilege. Requesting a Service (5) logon through RunasCs.exe creates a token matching a service logon session rather than a restricted/interactive session.

Why it matters in privilege escalation: Having SeImpersonatePrivilege enabled on a token allows impersonating privileged tokens (such as NT AUTHORITY\SYSTEM) when a privileged client connects over a named pipe or COM/RPC interface (the classic Potato-family escalation path).

==🔴Administrator on BACKUP-SQL01==

upload one of potato tools

![screenshot](screenshots/Pasted%20image%2020261130073908.png)

![screenshot](screenshots/Pasted%20image%2020261130075719.png)

Let's try to authenticate with new admin pass 

![screenshot](screenshots/Pasted%20image%2020261130075845.png)


![screenshot](screenshots/Pasted%20image%2020261130080604.png)


found Script In Shares\IT\Scripts 

![screenshot](screenshots/Pasted%20image%2020261130081620.png)

found password for $ServiceAccount:svc_ad_group_sync

![screenshot](screenshots/Pasted%20image%2020261130081836.png)

![screenshot](screenshots/Pasted%20image%2020261130082314.png)


==🟠VNC Password==
Going back, the PDF mentioned a VNC password stored in the registry, so I enumerated it with admin creds.  VNC password in Registry key  let's Enumerate it by using Admin creds 

![screenshot](screenshots/Pasted%20image%2020261130084313.png)


## HELPDESK-WKST.AVENFORD.HSM 10.0.1.8

![screenshot](screenshots/Pasted%20image%2020261130085012.png)

we authenticate as n.balton let's Get Bloodhound and see what this  user has 

Getting Bloodhound

![screenshot](screenshots/Pasted%20image%2020261130082602.png)



![screenshot](screenshots/Pasted%20image%2020261130085403.png)


this is interesting user 
![screenshot](screenshots/Pasted%20image%2020261130085547.png)



member of the Developers group 

![screenshot](screenshots/Pasted%20image%2020261130085640.png)



now let's change the user password 

![screenshot](screenshots/Pasted%20image%2020261130090013.png)

WinRM on DEV

![screenshot](screenshots/Pasted%20image%2020261130090331.png)


Now we got access to Dev

![screenshot](screenshots/Pasted%20image%2020261130090534.png)

![screenshot](screenshots/Pasted%20image%2020261130090641.png)


we have SeDebugPrivilege enabled. 

checking https://www.hackingarticles.in/windows-privilege-escalation-sedebugprivilege/ we can do this privilege through many ways 


1- try to dump lsass 
![screenshot](screenshots/Pasted%20image%2020261130091416.png)

Access denied 
Let's use method two 

2- 
![screenshot](screenshots/Pasted%20image%2020261130091359.png)

first create shell.exe using msfvenom

![screenshot](screenshots/Pasted%20image%2020261130092900.png)

![screenshot](screenshots/Pasted%20image%2020261130091714.png)

![screenshot](screenshots/Pasted%20image%2020261130093037.png)



then upload runner.exe


![screenshot](screenshots/Pasted%20image%2020261130093116.png)


we got connection

![screenshot](screenshots/Pasted%20image%2020261130093211.png)

Get the PID for winlogon

![screenshot](screenshots/Pasted%20image%2020261130093256.png)

migrate pid and we are administrator

![screenshot](screenshots/Pasted%20image%2020261130093410.png)

shell 
powershell

![screenshot](screenshots/Pasted%20image%2020261130095105.png)


disable the Windows Firewall for all network profiles so the tools can connect 
![screenshot](screenshots/Pasted%20image%2020261130095217.png)


![screenshot](screenshots/Pasted%20image%2020261130095621.png)

we have a plaintext password for p.sheen 


found user P.SHEEN member of group  Quarantined_Accounts  

![screenshot](screenshots/Pasted%20image%2020261130082853.png)

Since svc_ad_group_sync has GenericWrite on this group, I removed p.sheen from it 

![screenshot](screenshots/Pasted%20image%2020261130083354.png)


from PDF we have information User p.sheen is reported to hold GenericAll on an OU, and DC01 is reported exposed to CVE-2026-27912. The
OU distinguished name, trustee SID, effective descendant rights and host patch evidence remain outstanding.

![screenshot](screenshots/Pasted%20image%2020261130100806.png)

**CVE-2026-27912** (known as **ResetNightmare**) 
**Attack Mechanism:** A low-privileged user sets a `userPrincipalName` (UPN) matching a target account's `sAMAccountName`, requests an `NT-ENTERPRISE` TGT for `kadmin/changepw`, clears the UPN, and changes the target's password without knowing the current one


searching for an nxc module, I found resetnightmare 

![screenshot](screenshots/Pasted%20image%2020261130101557.png)

let's check --option 

![screenshot](screenshots/Pasted%20image%2020261130101745.png)

First, create a computer account, then run the attack 

![screenshot](screenshots/Pasted%20image%2020261130104059.png)



![screenshot](screenshots/Pasted%20image%2020261130104143.png)

we changed the DC Administrator password 

we got the second flag

![screenshot](screenshots/Pasted%20image%2020261130104418.png)


==🔴raise child==

![screenshot](screenshots/Pasted%20image%2020261130230944.png)


==🔴DC01.avenford.hsm==

![screenshot](screenshots/Pasted%20image%2020261130231307.png)




## Cross-Forest Golden Ticket

![screenshot](screenshots/Pasted%20image%2020261201000344.png)

it appears that there is a Cross Forest trust between `AVENFORD.HSM` and `FINANCE.AVENFORD.HSM`. 

First, upload the Ligolo agent 
![screenshot](screenshots/Pasted%20image%2020261130234711.png)

sudo ip tuntap add user pebble mode tun ligolo-double
sudo ip route replace 10.0.3.0/24 dev ligolo-double
then
![screenshot](screenshots/Pasted%20image%2020261130234909.png)


now we can reach  FIN-DC01.finance.avenford.hsm

![screenshot](screenshots/Pasted%20image%2020261130234946.png)



## FIN-DC01.FINANCE.AVENFORD.HSM 10.0.3.5

```jsx
net user f.begbie P@ssw0rd!
```

![screenshot](screenshots/Pasted%20image%2020261201010030.png)


Getting Bloodhound for FIN-DC01.FINANCE.AVENFORD.HSM

![screenshot](screenshots/Pasted%20image%2020261201010637.png)


```
 cat > /etc/krb5.conf << 'EOF'
[libdefaults]
  default_realm = AVENFORD.HSM
  dns_lookup_kdc = false
  dns_lookup_realm = false
  rdns = false

[realms]
  AVENFORD.HSM = {
    kdc = dc01.avenford.hsm
  }
  FINANCE.AVENFORD.HSM = {
    kdc = fin-dc01.finance.avenford.hsm
  }

[domain_realm]
  .avenford.hsm = AVENFORD.HSM
  avenford.hsm  = AVENFORD.HSM
  .finance.avenford.hsm = FINANCE.AVENFORD.HSM
  finance.avenford.hsm  = FINANCE.AVENFORD.HSM

[capaths]
  AVENFORD.HSM = { FINANCE.AVENFORD.HSM = . }
  FINANCE.AVENFORD.HSM = { AVENFORD.HSM = . }
EOF
```


First ###  Dump the AVENFORD krbtgt for Golden Ticket







Download powerview.py from https://github.com/aniqfakhrul/powerview.py, then run: 

then
![screenshot](screenshots/Pasted%20image%2020261201011333.png)
```
Get-DomainTrust
```

![screenshot](screenshots/Pasted%20image%2020261201011432.png)

checking Trust 
![screenshot](screenshots/Pasted%20image%2020261201011822.png)


We need to get krbtgt aes256
by using secretsdump.py
```
secretsdump.py 'avenford.hsm/Administrator@10.0.1.5' -hashes 
':6a5896445e98eebca8465222787de7e5'
```

![screenshot](screenshots/Pasted%20image%2020261201012359.png)

we can get the FINANCE domain SID from BloodHound from bloodhound

![screenshot](screenshots/Pasted%20image%2020261201012509.png)


Next, forge the ticket with ticketer.py 
```
ticketer.py -domain-sid 'S-1-5-21-1048708287-1341671667-2741674007' -domain AVENFORD.HSM -aesKey f1a0e42f9fe5be6783de88a99fa688f89b49d059a9253bc67bc4bde3d53c7af3 -extra-sid 'S-1-5-21-38961004-2841486220-3952997418-1131' -user-id 1109 f.begbie
```
![screenshot](screenshots/Pasted%20image%2020261201012637.png)


```
export KRB5CCNAME=f.begbie.ccache
```


![screenshot](screenshots/Pasted%20image%2020261201012748.png)

![screenshot](screenshots/Pasted%20image%2020261201012907.png)

==🔴We can issue the cifs ticket with `kvno`==

```
kvno host/fin-dc01.finance.avenford.hsm@FINANCE.AVENFORD.HSM
kvno cifs/fin-dc01.finance.avenford.hsm@FINANCE.AVENFORD.HSM
kvno RPCSS/fin-dc01.finance.avenford.hsm@FINANCE.AVENFORD.HSM 2>/dev/null
```

checking `klist`
![screenshot](screenshots/Pasted%20image%2020261201014038.png)

We can dump the administrator hash with `secretsdump.py` 
```
secretsdump.py -k -no-pass -target-ip 10.0.3.5 'avenford.hsm/f.begbie@fin-dc01.finance.avenford.hsm' -just-dc-user Administrator
```

![screenshot](screenshots/Pasted%20image%2020261201014147.png)


![screenshot](screenshots/Pasted%20image%2020261201014517.png)

The last machine to compromise is FIN-FS01.FINANCE.AVENFORD.HSM. We are already administrator on FIN-DC01.FINANCE.AVENFORD.HSM.

we can get hash for FIN-FS01.FINANCE.AVENFORD.HSM 

![screenshot](screenshots/Pasted%20image%2020261201020933.png)

then access it over WinRM

![screenshot](screenshots/Pasted%20image%2020261201020113.png)

I found a **VHDX** file

![screenshot](screenshots/Pasted%20image%2020261201020204.png)


![screenshot](screenshots/Pasted%20image%2020261201020559.png)

we need to **check the BitLocker Drive Encryption status and details for drive `G:`** 

using `manage-bde -status G:`
![screenshot](screenshots/Pasted%20image%2020261201020840.png)

This output shows that
**Driver G is an encrypted BitLocker data volume that is currently locked**, preventing anyone from reading its files or metadata until it is unlocked


i need to find `Store BitLocker recovery information in Active Directory Domain Service`

![screenshot](screenshots/Pasted%20image%2020261201021820.png)

then we can **unlock the BitLocker-encrypted drive `G:` using its 48-digit recovery password**

```
manage-bde -unlock G: -RecoveryPassword 706189-344168-059455-180213-191059-071929-156354-409167
```


![screenshot](screenshots/Pasted%20image%2020261201022316.png)

Now we can access G:\ 

![screenshot](screenshots/Pasted%20image%2020261201022454.png)

