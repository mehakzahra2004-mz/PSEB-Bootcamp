**ASSIGNMENT: 09**

**TRAINED BY: MR. WASEEM ABBAS KHAN**

**SUBMITTED BY: MEHAK ZAHRA**

**COHORT: PSEB-CYBER-ISB-02**

**DEADLINE: 12<sup>TH</sup> DECEMBER, 2026**

**TASK: A (PHISHING TOOL)**

1.  **Run either SEToolkit or Zphisher and capture a submission on your
    own test account**

- First of all, select the number of which you want to make a fake URL.
  In this case, it is taken 13 i.e. Snapchat.

<img src="./media/image1.png" style="width:6.5in;height:2.50417in" />

- Now select the port forwarding service, and here it is taken number 2
  i.e. Cloudflared.

- If you want a custom port then select “Y” otherwise “N”. in this case,
  default port is used.

<img src="./media/image2.png" style="width:6.5in;height:1.89097in" />

- After launching, it asked to customize the URL (Masked URL). In this
  case it is customized as the login page.

<img src="./media/image3.png" style="width:6.5in;height:0.90833in" />

- Then it gave the URL. Open it in browser.

<img src="./media/image4.png" style="width:6.5in;height:1.09097in" />

- And the login page of Snapchat is appeared as a legit page.

<img src="./media/image5.png" style="width:6.5in;height:2.56181in" />

------------------------------------------------------------------------

2.  **Show the captured credentials or POST data, with the tool's output
    visible**

- On the login page, the credentials were tried to login and those
  credentials were captured by the zphisher as show in the image below.

<img src="./media/image6.png" style="width:6.5in;height:2.10486in" />

------------------------------------------------------------------------

3.  **Explain in three sentences why the page was believable and what
    one visual detail gave it away**

- The page was believable because zphisher copied the exact HTML, CSS of
  original snapchat website i.e. same login page design. Users can
  easily get phished from this due to familiar appearance. One visual
  detail that could give it away is the browser’s URL, as it doesn’t
  show the official snapchat login domain.

------------------------------------------------------------------------

4.  **State which single browser or mail filter behavior would have
    stopped it**

- A browser’s safe browsing feature could warn suers before opening a
  suspicious link.

------------------------------------------------------------------------

**TASK: B (LOCATION TRACKING)**

1.  **Run Seeker or Storm-Breaker and obtain coordinates from a device
    you own**

- Start the storm-breaker and start ngrok http 2525 service.

<img src="./media/image7.png" style="width:6.5in;height:1.37569in" />

------------------------------------------------------------------------

2.  **Show the coordinates, the reported accuracy in metres, and the
    maps link**

- Before opening storm-breaker’s URL. No location is being showed.

<img src="./media/image8.png" style="width:6.5in;height:2.37222in" />

- After opening storm-breaker’s URL. The location of victim is being
  showed.

<img src="./media/image9.png" style="width:6.5in;height:2.45in" />

- **Coordinates:** 33.765717665386276, 72.74215278909617

- **Google Maps Link:**
  <https://google.com/maps/place/33.765717665386276+72.74215278909617>

- As shown in the image below, the URL was successfully accessed.

<img src="./media/image10.png" style="width:6.5in;height:2.34167in" />

------------------------------------------------------------------------

3.  **List every browser permission prompt that appeared, in order**

- <u>Allow Location Access</u>

  Only one browser permission prompt appeared during the test,
  requesting access to the device's location.

------------------------------------------------------------------------

4.  **Explain the difference between GPS accuracy and IP geolocation,
    with your own measured numbers**

- GPS uses satellite signals to identify a device's location more
  precisely, while IP geolocation uses an IP address to estimate the
  user's approximate location, usually at city or regional level.

  **<u>Measurement</u>**:

| **Measurement** |   **Result**   |
|:---------------:|:--------------:|
|  GPS Latitude   |   33.7657177   |
|  GPS Longitude  |   72.7421528   |
|   IP Address    | 187.52.227.193 |

------------------------------------------------------------------------

**TASK: C (EMAIL SPOOF AND ANALYSIS)**

1.  **Send a spoofed message to your own mailbox and screenshot where it
    landed**

- Sent a display-name spoofed mail ("Security Teams", subject "Action
  Required") to own mailbox, passed domain checks and landed in Inbox.

<img src="./media/image11.png" style="width:6.5in;height:3.09236in" />

------------------------------------------------------------------------

2.  **Paste the Authentication-Results line and interpret each of the
    three results**

<img src="./media/image12.png" style="width:6.5in;height:2.75486in" />

- **SPF:** Checks if sending server IP is allowed by sender domain's SPF
  record (pass = allowed).

- **DKIM:** Checks if cryptographic signature matches sender domain and
  message was not altered (pass = valid).

- **DMARC:** Checks SPF/DKIM alignment with “From” domain and applies
  domain policy (none/quarantine/reject).

------------------------------------------------------------------------

3.  **Find one header field that a defender could use as a reliable
    indicator, and say why**

- **Authentication-Results** is added by the receiving mail server after
  checking the email. It is more reliable because the sender cannot
  easily fake it.

------------------------------------------------------------------------

4.  **Explain in four sentences why display-name spoofing survives every
    authentication mechanism**

- Display-name spoofing changes only the name shown to the receiver,
  while the actual email address stays the same. SPF, DKIM and DMARC
  check the sender's server, email signature, and domain, not the
  display name. So, the email can pass these checks and reach the inbox.
  Users may get fooled if they only look at the name and do not check
  the actual email address.

------------------------------------------------------------------------

**TASK: D (SIEM EVIDENCE)**

1.  **Wazuh dashboard reachable, screenshot of the overview**

<img src="./media/image13.png" style="width:6.5in;height:2.96875in" />

------------------------------------------------------------------------

2.  **One FIM alert for a file added, one for modified, one for deleted,
    with rule ids**

- **<u>Windows Configuration</u>**:

  First of all, add **<u>“\<directories check_all="yes"
  report_changes="yes"
  whodata="yes"\>C:\Users\user\Desktop\</directories\></u>**” in the
  ossec.conf file.

<img src="./media/image14.png" style="width:6.5in;height:1.72153in" />

- Restart the wazuh service.

<img src="./media/image15.png" style="width:6.5in;height:0.54236in" />

- Now create, modify and delete the file on the path Desktop. Then
  checking the alerts on wazuh dashboard.

1.  rule.id:554 (created/added)

<img src="./media/image16.png" style="width:6.5in;height:2.94167in" />

2.  rule.id:553 (deleted)

<img src="./media/image17.png" style="width:6.5in;height:2.95833in" />

3.  rule.id:550 (modified)

<img src="./media/image18.png" style="width:6.5in;height:2.98194in" />

------------------------------------------------------------------------

3.  **SCA score for one agent, plus three failing checks explained**

- SCA Score of Windows agent is 33%.

<img src="./media/image19.png" style="width:6.5in;height:2.95833in" />

- **<u>3 failed checks</u>:**

  Filter the search to only show the “Failed” checks.

<img src="./media/image20.png" style="width:6.5in;height:2.98403in" />

1.  **Ensure 'Minimum password length' is set to '14 or more
    character(s)'**

- **Check ID:** 26003 (CIS 1.1.4 / CIS CSC 5.2)

- **What it tests:** It uses the net.exe accounts command to check if
  the minimum password length is set to at least 14 characters. This
  helps protect the system from weak passwords and password attacks.

- **Fix:** Open Local Security Policy (secpol.msc) or Group Policy. Go
  to Account Policies \> Password Policy \> Minimum password length and
  set it to 14 characters or more.

2.  **Ensure 'Password must meet complexity requirements' is set to
    'Enabled'**

- **Check ID:** 26004 (CIS 1.1.5 / CIS CSC 5.2)

- **What it tests:** It checks whether password complexity is enabled.
  This means passwords should include uppercase and lowercase letters,
  numbers and special characters to make them harder to guess.

- **Fix:** Open Local Security Policy (secpol.msc) or Group Policy. Go
  to Account Policies \> Password Policy \> Password must meet
  complexity requirements and set it to Enabled.

3.  **Ensure 'Account lockout threshold' is set to '5 or fewer invalid
    logon attempt(s)'**

- **Check ID:** 26007 (CIS 1.2.2 / CIS CSC 4.10)

- **What it tests:** It uses the net.exe accounts command to check if an
  account gets locked after 1–5 incorrect login attempts. This helps
  prevent repeated password-guessing attacks.

- **Fix:** Open Local Security Policy (secpol.msc) or Group Policy. Go
  to Account Policies \> Account Lockout Policy \> Account lockout
  threshold and set it to any value between 1-5.

------------------------------------------------------------------------

4.  **One paragraph: given a phishing email at 10:04 and a login from a
    new country at 10:07, which log sources would you correlate and what
    would the alert look like?**

- The SIEM should combine email logs to identify the phishing email
  received at 10:04, endpoint or proxy logs to check whether the user
  clicked the link and authentication logs to detect the login from a
  new country at 10:07. Since the suspicious login happened just three
  minutes after the phishing email, the SIEM should generate a
  high-severity alert showing the timeline, sender details, source IP,
  country and login result so the SOC team can investigate possible
  account compromise.

------------------------------------------------------------------------

**TASK: E (COUNTERMEASURES BRIEF)**

| **Technique** | **Likely control** | **The honest reason it is not deployed** |
|:---|:---|:---|
| Credential harvesting page \[1\] | Use Multi Factor Authentication, such as security keys or passkeys, to prevent stolen passwords from being used to access accounts. | Organizations may delay deployment because it requires changes to existing login systems, user training, and support for employees who have difficulty using or lose their security keys. |
| Location tracking link \[2\] | Set browser policies to block location access by default and allow it only for trusted websites when required. | Strict blocking can affect legitimate services such as maps, delivery websites, and other applications that need location access. |
| Spoofed email \[3\] | Implement SPF, DKIM, and DMARC, and use a strict DMARC policy to reject unauthenticated emails. | Incorrect email configurations, forwarding, and third-party email services can cause genuine emails to fail authentication. Organizations may delay strict rejection because it could block legitimate business emails. |
| Undetected intrusion \[4\] | Use SIEM and EDR tools to monitor system activity, detect suspicious behavior, and generate security alerts. | These tools require expensive licences, skilled staff, and continuous configuration. Too many false alerts can also cause alert fatigue, making real threats harder to identify. |

# **References**

| \[1\] | \[Online\]. Available: https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf. |
|----|:---|
| \[2\] | \[Online\]. Available: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/defaultgeolocationsetting. |
| \[3\] | \[Online\]. Available: https://www.cyber.gc.ca/en/guidance/implementation-guidance-email-domain-protection. |
| \[4\] | \[Online\]. Available: https://www.cisa.gov/resources-tools/resources/guidance-siem-and-soar-implementation. |

------------------------------------------------------------------------
