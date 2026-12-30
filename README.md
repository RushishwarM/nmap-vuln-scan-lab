# Nmap Vulnerability Scan Lab — Active Directory Domain Controller

## Scope
Authorized scan of my own home lab only. Target: Windows Server VM `DC01` (192.168.50.10), domain `lab.local`, VMware Workstation. Scanner: Nmap 7.80 on Windows host.

## Commands
```powershell
winget install Insecure.Nmap
nmap -sV -O 192.168.50.10
nmap --script smb2-security-mode -p445 192.168.50.10
nmap --script ldap-rootdse -p389 192.168.50.10
```

## Findings
Open ports identify a Domain Controller: 53 DNS, 88 Kerberos, 135 RPC, 139 NetBIOS, 389/3268 LDAP/Global Catalog, 445 SMB, 464 kpasswd, 593 RPC/HTTP, 636/3269 LDAPS. 989 filtered ports. OS fingerprint: Windows Server 2016 (93% guess).

1. **SMB signing — PASS:** `Message signing enabled and required` (SMB 2.02). Protected against SMB relay.
2. **LDAP information disclosure — INFO:** Anonymous RootDSE query reveals domain `DC=lab,DC=local`, DC name, functional level 7, SASL mechanisms (GSSAPI, GSS-SPNEGO, DIGEST-MD5). Normal for AD, but useful recon for an attacker.
3. **Attack surface:** Kerberos/LDAP/SMB exposure is expected on a DC; must never be internet-facing. Keep patched, monitor 88/389/445 in SIEM.

## Lessons
`-sV` = service versions, `-O` (capital) = OS detection, `-o` = output file. Version banners enable CVE lookup in NVD.

## Remediation / Hardening
Enforce LDAP signing/channel binding, disable SMBv1, patch monthly, segment DCs, alert on anonymous LDAP and Kerberos anomalies.
