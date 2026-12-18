**Digital Forensics and Cybersecurity Bootcamp**

**Assignment — Active Directory Penetration Testing (GOAD-Mini:
sevenkingdoms.local)**

|  | PSEB-CYB-2 |
|----|----|
| **Marks / Target** | 100 marks total \| Target: KINGSLANDING (192.168.56.10), sevenkingdoms.local |
| **Credentials** | robert.baratheon / iamthekingoftheworld (ordinary user, no admin rights) |
| **Rules** | Open notes (your own lab manual only). Restore the baseline snapshot before starting. |
| **Submission** | One PDF: every screenshot + every exact-answer line filled in. Name and roll number on page 1. |

# **Name: Mehak Zahra**

------------------------------------------------------------------------

# Tasks

**1.** Scan the DC (ping + the 12-port nmap command from class) and
identify its OS from the TTL.

<img src="./media/image1.png" style="width:7.25in;height:2.975in" />

- *<u>TTL observed</u>: 128*

- *<u>OS family</u>: Windows*

------------------------------------------------------------------------

**2.** Run an SMB null-session check and an anonymous LDAP root DSE
query.

<img src="./media/image2.png" style="width:7.25in;height:2.75556in" />

- *<u>Null Auth allowed (Y/N)</u>: Yes*

  ------------------------------------------------------------------------

- *<u>Domain naming context</u>: DC=sevenkingdoms,DC=local*

  ------------------------------------------------------------------------

------------------------------------------------------------------------

**3.** Using robert.baratheon's ticket, enumerate all domain users and
the Domain Admins group.

<img src="./media/image3.png" style="width:7.25in;height:2.84653in" />

<img src="./media/image4.png" style="width:7.25in;height:0.85069in" />

- *<u>Total users</u>: 15*

- *<u>Domain Admins members</u>: Administrator, cersei.lannister*

------------------------------------------------------------------------

**4.** AS-REP roast the domain, then crack the recovered hash offline
with rockyou.txt.

<img src="./media/image5.png" style="width:7.25in;height:1.53056in" />

<img src="./media/image6.png" style="width:7.25in;height:3.02014in" />

<img src="./media/image7.png" style="width:7.25in;height:1.64792in" />

- *<u>Roastable username</u>: renly.baratheon*

- *<u>Cracked password</u>: summer*

------------------------------------------------------------------------

**5.** Retrieve GptTmpl.inf from SYSVOL and read the domain password
policy.

<img src="./media/image8.png" style="width:7.25in;height:2.89167in" />

- *Min length: 5*

- *Complexity: 0*

- *LockoutBadCount: 5*

- *LockoutDuration: 5*

------------------------------------------------------------------------

**6.** Attempt Kerberoasting with your newest credential. State the
result and explain why in 1-2 sentences.

<img src="./media/image9.png" style="width:7.25in;height:0.92222in" />

- *<u>Result</u>: No entries found!*

- <u>Why</u>: No user account holds a service principal name in this
  domain. Only the machine account and krbtgt own SPNs, and machine
  accounts use long random passwords that do not crack usefully.
  Kerberoasting is therefore negative here.

------------------------------------------------------------------------

**7.** Collect the domain with BloodHound and write Cypher queries to
trace the full rights path from robert.baratheon to the KINGSLANDING
computer object. You choose the queries.

**Query 1:** MATCH p=(g:Group {name:"SMALL
COUNCIL@SEVENKINGDOMS.LOCAL"})-\[r\]-\>(n) RETURN p

<img src="./media/image10.png" style="width:7.25in;height:3.05417in" />

**Query 2:** MATCH p=(g:Group
{name:"DRAGONSTONE@SEVENKINGDOMS.LOCAL"})-\[r\]-\>(n) RETURN p

<img src="./media/image11.png" style="width:7.25in;height:3.05069in" />

**Query 3:** MATCH p=(g:Group
{name:"KINGSGUARD@SEVENKINGDOMS.LOCAL"})-\[r\]-\>(n) RETURN p

<img src="./media/image12.png" style="width:7.25in;height:3.05069in" />

**Query 4:** MATCH p=(u:User
{name:"STANNIS.BARATHEON@SEVENKINGDOMS.LOCAL"})-\[r\]-\>(n) RETURN p

<img src="./media/image13.png" style="width:7.25in;height:3.04444in" />

- *<u>Full path, hop by hop</u>: robert → Small Council → DragonStone →
  KingsGuard → stannis → KINGSLANDING (DC).*

------------------------------------------------------------------------

**8.** Short answer: robert.baratheon is not a Domain Admin, yet the
path above reaches full control of the domain controller. In 2-3
sentences, explain how this is possible.

- Robert was not a Domain Admin, but he was part of groups (Small
  Council, DragonStone, KingsGuard) with misconfigured permissions like
  AddMember, WriteOwner, and GenericAll. He used these permissions step
  by step to gain control of the groups and eventually the domain
  controller, achieving full domain access.

------------------------------------------------------------------------
