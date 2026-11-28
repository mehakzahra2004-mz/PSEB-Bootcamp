**ASSIGNMENT: 08**

**TRAINED BY: MR. WASEEM ABBAS KHAN**

**SUBMITTED BY: MEHAK ZAHRA**

**COHORT: PSEB-CYBER-ISB-02**

**DEADLINE: 28<sup>TH</sup> NOVEMBER, 2026**

**TASK: A (SESSION INTERCEPTION REPORT)**

**Part A (Capture & Filter)**

**<u>Setup</u>**:

- Kali (attacker): 192.168.100.4

- Metasploiable2 (target): 192.168.100.3

- Windows (victim): 192.168.100.5

- Gateway: 192.168.100.1

------------------------------------------------------------------------

1.  Produce a capture of at least 300 frames. State the capture filter
    used and why.

<img src="./media/image1.png" style="width:6.5in;height:0.42708in" />

- **<u>cmd</u>**: tshark -i eth0 -c 300 capture.pcap -f “host
  192.168.100.3”

- This command was used to capture only target’s 300 frames and reducing
  noise.

------------------------------------------------------------------------

2.  Give a display filter and frame count for: traffic to and from the
    target; traffic from the target only; only HTTP requests.

- 10 packets are non-IPv4 frames in capture.pcap

<img src="./media/image2.png" style="width:6.5in;height:0.32847in" />

- <u>Traffic to and from the target</u>:

ip.addr filters both source and destination

- 290/300 packets were filtered. The remaining 10 are non-IPv4 frames.

<img src="./media/image3.png" style="width:6.5in;height:0.30833in" />

- <u>Traffic from the target</u>:

ip.src filters only those packets coming from source.

- 141/300 packets were coming only from source

<img src="./media/image4.png" style="width:6.5in;height:0.32847in" />

- <u>HTTP Requests</u>:

http.request filters HTTP packets.

- Only 4 packets were HTTP requests

------------------------------------------------------------------------

3.  Show the range-filter trap: the wrong form returning too many
    frames, the correct form, and why the wrong one over-matches.

<img src="./media/image5.png" style="width:6.5in;height:1.42569in" />

- First, capture the mixed traffic i.e. different IP addresses in
  mix.pcap

<img src="./media/image6.png" style="width:6.5in;height:0.34583in" />

- As shown in the image above, ip.addr \>= 8.8.8.1 and ip.addr \<=
  8.8.8.255 is a wrong filter and returns 127 packets. It over-matched
  49 extra frames belonging to 1.1.1.1 which are outside 8.8.8.0/24
  range.

<img src="./media/image7.png" style="width:6.5in;height:0.30833in" />

- As shown in the image above, ip.addr == 8.8.8.0/24 is the correct
  filter and returns 78 packets, matching only the traffic involving
  8.8.8.8 (8.8.8.0/24).

**Reason of Over-Matching:**

In Wireshark/tshark, ip.addr checks both source and destination IP
addresses separately. In this case, 192.168.100.4 matches ip.addr \>=
8.8.8.1, while 1.1.1.1 matches ip.addr \<= 8.8.8.255. As a result, 49
packets outside the 8.8.8.0/24 range are also included in the results.

------------------------------------------------------------------------

**Part B (What the attacker sees)**

1.  Extract a username and password from the HTTP capture. Show the
    exact tshark command, not a screenshot.

<img src="./media/image8.png" style="width:6.5in;height:0.36944in" />

- **<u>cmd</u>**: “ tshark -r http.pcap -Y "http.request.method == POST"
  -T fields -e frame.number -e ip.src -e ip.dst -e http.request.uri ”

- Finding the post requests. As shown in the image above, the second IP
  is matasploitable IP which contains the login information.

<img src="./media/image9.png" style="width:6.5in;height:0.91806in" />

- **<u>cmd</u>**: “ tshark -r http.pcap -Y "http.request.method == POST"
  -T fields -e http.file_data ”

- “-e http.file_data” gives only the hex form of credentials

- **<u>cmd</u>**: “ tshark -r http.pcap -Y "http.request.method == POST"
  -T fields -e http.file_data \| tr -d ":" \| xxd -r -p ”

- So we piped through “tr -d ":" \| xxd -r -p” to read the credentials.

------------------------------------------------------------------------

2.  Extract the session cookie and reuse it with curl. Include the
    command and the response.

<img src="./media/image10.png" style="width:6.5in;height:2.66667in" />

<img src="./media/image11.png" style="width:6.5in;height:2.65764in" />

Reusing the captured session cookie in curl returned HTTP/1.1 200 OK and
opened the logged-in page without asking for a username or password.
This shows that anyone with the session cookie can access the session.

------------------------------------------------------------------------

3.  Assess the cookie flags. For each missing flag, state the specific
    attack it enables.

<img src="./media/image12.png"
style="width:6.48611in;height:0.36806in" />

The Set-Cookie header includes path=/ and security=high, while the
HttpOnly, Secure, and SameSite flags are missing:

- **Missing HttpOnly flag:** Allows client-side scripts to access the
  cookie, which enables Cross-Site Scripting (XSS) session theft.

- **Missing Secure flag:** Allows the cookie to be sent over unencrypted
  HTTP, which enables Man-in-the-Middle (MitM) interception or sniffing.

- **Missing SameSite flag:** Allows the cookie to be sent with
  cross-site requests, which enables Cross-Site Request Forgery (CSRF)
  attacks.

------------------------------------------------------------------------

**Part C (Man in the Middle)**

1.  Build a working ARP-poisoning MITM on your lab segment. Prove it
    with the victim's ARP table and a capture on the attacker.

<img src="./media/image13.png" style="width:6.5in;height:0.48819in" />

- Enable IP Forwarding, so that it does not block the target’s traffic.

<img src="./media/image14.png" style="width:6.5in;height:1.26389in" />

- Note down the IPv4 and MAC address of the attacker machine.

- IP Adress: 192.168.100.4 and MAC Address: 08:00:27:58:05:9e

- Start bidirectional ARP poisoning

<img src="./media/image15.png" style="width:6.5in;height:1.25069in" />

- **<u>cmd</u>**: “ sudo arpspoof -I eth0 -t “<u>Windows IP</u>”
  “<u>Default Gateway</u>” ”

- This will tell the target about gateway

<img src="./media/image16.png" style="width:6.5in;height:1.31181in" />

- **<u>cmd</u>**: “ sudo arpspoof -I eth0 -t “<u>Default Gateway</u>”
  “<u>Windows IP</u>” ”

- This will tell the gateway about target

<img src="./media/image17.png"
style="width:6.49929in;height:4.47628in" />

- This is victim’s ARP table which shows the MAC Address of attacker
  machine in front of Gateway IP i.e. 08:00:27:58:05:9e

<img src="./media/image18.png" style="width:6.5in;height:4.88889in" />

- First start the packet capturing with

- **<u>cmd</u>**: “ sudo tcpdump -i eth0 host 192.168.100.5-w mitm.pcap
  ”

- Then try to login on any website (http/https) on target machine to
  capture the packets.

<img src="./media/image19.png" style="width:6.5in;height:2.68403in" />

- mitm.pcap confirms spoofed ARP replies alongside forwarded TCP, HTTP
  (port 80), and TLS/SSL (port 443) traffic from the victim machine.

------------------------------------------------------------------------

2.  Explain why ip_forward is required and what the victim observes when
    it is off.

- **<u>IP_Forward</u>**:

  ARP poisoning redirects the victim's network traffic to the attacker's
  MAC address. Enabling ip_forward allows the system to forward the
  intercepted packets to their original destination, keeping the MITM
  connection active without interrupting normal network communication.

- **<u>Victim’s Observation:</u>**

  When ip_forward is disabled, the system stops forwarding the
  redirected packets. As a result:

<!-- -->

- Websites may fail to load or take too long to open.

- Active connections, logins, and downloads may stop working.

- Internet connectivity may appear lost even though the network adapter
  is still connected.

- This can cause a Denial-of-Service (DoS) effect on the victim.

------------------------------------------------------------------------

3.  Give the client three controls, in the order they would be deployed,
    and say what each one stops and what it does not.

**1. Dynamic ARP Inspection (DAI) with DHCP Snooping**

- **What it stops:** It intercepts, logs, and discards ARP packets with
  invalid IP-to-MAC address bindings. This capability protects the
  network from certain man-in-the-middle attacks. Dynamic ARP inspection
  ensures that only valid ARP requests and responses are relayed. \[1\]

- **What it does not stop:** Dynamic ARP inspection is an ingress
  security feature. It does not perform any egress checking. Dynamic ARP
  inspection is not effective for hosts connected to switches that do
  not support dynamic ARP inspection or that do not have this feature
  enabled. \[1\]

**2. HTTPS / TLS Encryption (Secure Transport)**

- **What it stops:** A cookie with the Secure attribute is only sent to
  the server with an encrypted request over the HTTPS protocol. It's
  never sent with unsecured HTTP (except on localhost, although this
  exception is not supported by Safari), which means manipulator in the
  middle (MITM) attackers can't access it easily. \[2\]

- **What it does not stop:** However, don't assume that Secure prevents
  all access to sensitive information in cookies. For example, someone
  with access to the client's hard disk (or JavaScript if the HttpOnly
  attribute isn't set) can read and modify the information. \[2\]

**3. Cookie Security Attributes (HttpOnly, Secure, SameSite)**

- **What it stops:** A cookie with the HttpOnly attribute can't be
  accessed by JavaScript, for example using Document.cookie. It can only
  be accessed when it reaches the server. This precaution helps mitigate
  cross-site scripting (XSS) attacks. \[3\]

- **What it does not stop:** SameSite helps against cross-site request
  forgery but OWASP treats it as defense in depth, not a replacement for
  CSRF tokens. HttpOnly does not stop XSS. It only limits one thing an
  attacker can steal. \[4\]

# **References**

| \[1\] | "Cisco Systems," \[Online\]. Available: https://www.cisco.com/en/US/docs/switches/lan/catalyst3850/software/release/3.2_0_se/multibook/configuration_guide/b_consolidated_config_guide_3850_chapter_0110111.pdf. |
|----|----|
| \[2\] | \[Online\]. Available: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies. |
| \[3\] | \[Online\]. Available: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies. |
| \[4\] | \[Online\]. Available: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html. |

------------------------------------------------------------------------

**TASK: B (ANONYMITY & THE DARK WEB)**

1.  Find your public IP three ways: curl ipify, curl ipinfo.io/json, and
    browserleaks.com. Record all three and note what extra information
    ipinfo gives you. ***(Your IP)***

<img src="./media/image20.png" style="width:6.5in;height:0.78611in" />

- curl <https://api.ipify.org>

<img src="./media/image21.png" style="width:6.5in;height:1.38264in" />

- curl ipinfo.io/json

<img src="./media/image22.png" style="width:6.5in;height:2.45347in" />

- https://browserleaks.com/ip

**<u>Difference</u>**

------------------------------------------------------------------------

1<sup>st</sup> command shows only the public IP of your Kali Linux,
2<sup>nd</sup> command shows the public IP along with all other details
including ISP, city, country, region, postal code etc. in the terminal
in JSON formar while 3<sup>rd</sup> link checks the privacy and VPN
leaks of the browser in detail.

------------------------------------------------------------------------

------------------------------------------------------------------------

2.  Start the tor service, confirm port 9050 is listening, then fetch
    your IP both directly and through --socks5-hostname. Explain why the
    two differ. ***(Tor Service)***

<img src="./media/image23.png" style="width:6.5in;height:1.5861in" />

- Starting the tor service and checking its status. As shown in the
  image below, it is active.

<img src="./media/image24.png" style="width:6.5in;height:0.28819in" />

- Port 9050 is listening.

<img src="./media/image25.png" style="width:6.5in;height:0.30833in" />

- Fetching IP from curl <https://api.ipify.org>

<img src="./media/image26.png" style="width:6.5in;height:0.35556in" />

- Fetching IP from curl --socks5-hostname 127.0.0.1:9050
  <https://api.ipify.org>

**<u>Difference</u>**

“<u>curl</u> <https://api.ipify.org>” fetched the actual public IP of
Kali Linux, while “<u>curl --socks5-hostname 127.0.0.1:9050</u>
<https://api.ipify.org>” hides the actual IP and shows the Tor exit
node’s IP. It do so by circulating over Tor network.

------------------------------------------------------------------------

3.  Route curl through proxychains and fetch your IP. Then try the same
    with nmap -sS and with nmap -sT against scanme.nmap.org, and explain
    which one actually went through Tor.

    (***Tor Leak)***

<img src="./media/image27.png" style="width:6.5in;height:1.62014in" />

- First open the config file of proxychains4 i.e. “nano
  /etc/proxychains4.conf” and set to dynamic and unset static.

<img src="./media/image28.png" style="width:6.5in;height:0.90833in" />

- Also, change “socks4” to “socks5”

<img src="./media/image29.png" style="width:6.5in;height:1.20278in" />

- Then start the tor service and fetch your IP.

- **<u>cmd</u>**: “ proxychains4 curl <https://api.ipify.org> ”

<img src="./media/image30.png" style="width:6.5in;height:1.63958in" />

- Now scanning “scanme.nmap.org”.

<img src="./media/image31.png" style="width:6.5in;height:2.63542in" />

- **<u>cmd</u>**: “ sudo proxychains4 nmap -sT scanme.nmap.org ”

<img src="./media/image32.png" style="width:6.5in;height:1.11667in" />

- **<u>cmd</u>**: “ sudo proxychains4 nmap -sS scanme.nmap.org ”

From both scans, it is observed that -sT scan passed through tor socks5
proxy (127.0.0.1:9050), as confirmed by the “\[proxychains\] Dynamic
chain ... 127.0.0.1:9050 ... OK” logs and open port results (22, 80,
9929). As no dynamic chain proxy logs appeared in -sS scan result and it
stopped with retransmission cap hit (10). Because -sS scan produces
half-open raw packets and tor only supports full TCP streams that’s why
-sS scan didn’t go through tor.

------------------------------------------------------------------------

4.  Build a single onion service serving a page of your own. Prove it
    three ways: the local curl works, the hostname file is 56
    characters, and the address loads in Tor Browser.

<img src="./media/image33.png" style="width:6.5in;height:2.725in" />

- The local curl returns the html page, we have made.

<img src="./media/image34.png" style="width:6.5in;height:0.90486in" />

- **<u>cmd</u>**: “ sudo cat /var/lib/tor/MyDarkWeb/hostname \| sed
  's/\\.onion//' \| tr -d '\n' \| wc -c ”

- The hostname file is 56 characters as seen by the command.

<img src="./media/image35.png" style="width:6.5in;height:2.88056in" />

- The .onion site is running in tor browser.

------------------------------------------------------------------------

5.  Run tor --verify-config as root and then as debian-tor. Record both
    outputs and explain why one fails. This is a trap every student
    hits. ***(Verify-config)***

<img src="./media/image36.png" style="width:6.5in;height:0.37986in" />

- First, uncomment the data directory in /etc/tor/torrc file so that the
  tor service read the actual file i.e. “/var/lib/tor” and not
  “\$HOME/.tor” which is, by default, root folder and have all
  privileges.

<img src="./media/image37.png" style="width:6.5in;height:1.58958in" />

- Running “ sudo tor –verify-config” shows failed to validate config.
  This is because root user don’t have permissions to verify the config
  file as tor’s data directory’s (/var/lib/tor) owner is debian-tor, not
  root. This permission was denied by the tor service, not the Linux.

------------------------------------------------------------------------
