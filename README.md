<img src="assets/terminal.svg" width="100%" alt="A terminal. whoami says krnlbash, Muhammad Abdullah Maaz. cat motto.txt says Bashing the kernel, one shell at a time. cat flag.txt says Permission denied.">

Hi, I'm Muhammad Abdullah Maaz, a BS Cybersecurity student at Air University (NCSA), Islamabad. I'm mostly into blue team and DFIR.

I learn by building things, breaking them on purpose and writing down what happened, including the parts that didn't work. Have a look around. There's a flag hidden on this page too.

**Right now:** I found a gap in glibc's buffer overflow protection when programs are built with Clang. It's filed as [bug 35247](https://sourceware.org/bugzilla/show_bug.cgi?id=35247), and the patch I'm carrying forward from Adrian Ratiu's original work is waiting for review.

#### Projects

Click one to take a look.

<details>
<summary><a href="https://github.com/krnlbash/flagsift">flagsift</a> · command line tool that takes a first look at a CTF challenge, still in alpha</summary>
<br>

You give it a file and it tells you what it is, what stands out and where to start.

<img src="https://raw.githubusercontent.com/krnlbash/flagsift/main/docs/demo.gif" width="100%" alt="flagsift looking at a few challenge files">

</details>
<details>
<summary><a href="https://github.com/krnlbash/modbus-mirage">modbus-mirage</a> · Modbus TCP lab with a simulated PLC and two gateways that protect it</summary>
<br>

Modbus has no login, so I built a safe copy of the problem and then tried to defend it.

```text
client  ->  gateway  ->  simulated PLC

level 1    no gateway, anyone can change the values
level 2    the gateway blocks writes that aren't allowed
level 3    it also locks out anyone who keeps poking around
```

</details>
<details>
<summary><a href="https://github.com/krnlbash/stackflow-security-lab">stackflow-security-lab</a> · how common memory bugs work, in C++. Started as my data structures project</summary>
<br>

Every bug runs twice with the same input, once broken and once fixed.

<img src="https://raw.githubusercontent.com/krnlbash/stackflow-security-lab/main/docs/demo-attack.svg" width="100%" alt="One bug shown broken and fixed">

</details>
<details>
<summary><a href="https://github.com/krnlbash/skyshield-defence-network">skyshield-defence-network</a> · six site network in Cisco Packet Tracer with firewalls, IPsec and OSPF</summary>
<br>

A network for a made-up air force. All 39 live tests pass. Three failed at first, and how I fixed them is written up too.

<img src="https://raw.githubusercontent.com/krnlbash/skyshield-defence-network/main/docs/images/topology.png" width="100%" alt="The network topology in Packet Tracer">

</details>
<details>
<summary><a href="https://github.com/krnlbash/lib60870-fuzz">lib60870-fuzz</a> · fuzzing a power grid protocol parser</summary>
<br>

I went looking for a memory bug and didn't find one in 12.9 million runs. The harness is here anyway, along with a known bug that proves it's really looking.

</details>
<details>
<summary><a href="https://github.com/krnlbash/tcm-noob-village-ctf-2026">TCM Noob Village</a> and <a href="https://github.com/krnlbash/techbiz-academy-labs-writeups">TechBiz Academy</a> · beginner CTF and lab writeups</summary>
<br>

18 challenges from the TCM Security CTF at DEF CON 2026, and the simulated practice labs from TechBiz Academy.

</details>

#### There's a flag on this page

It looks like `krnlbash{...}` and it's a beginner one. Have a go, you'll want a computer for it.

<details>
<summary>Stuck?</summary>
<br>

1. The bytes under `hint.bin` say something.
2. Once you've done what they say, look for the line that doesn't belong.
3. If it ends with `=`, that's a clue too.
4. Decoded it and it still looks like nonsense? You've seen that format on this page already.

</details>
<details>
<summary>Got it?</summary>
<br>

```bash
echo -n 'krnlbash{your_answer}' | sha256sum | cut -c1-12
```

If that prints `e5c99bf77622`, nice one. If you'd rather cheat, [flagsift](https://github.com/krnlbash/flagsift) finds it too.

</details>

#### Tools

Comfortable with C++ and Linux, still getting better at Python and Bash<br>
Worked with Wireshark, Splunk, Wazuh, Cisco Packet Tracer, MITRE ATT&CK and the NIST IR process

#### Certifications

<img src="assets/certs/isc2.png" width="18" height="18" align="absmiddle" alt="ISC2 logo">&nbsp; ISC2 Certified in Cybersecurity (CC)<br>
<img src="assets/certs/skillfront.png" width="18" height="18" align="absmiddle" alt="SkillFront logo">&nbsp; ISO/IEC 27001:2022 Information Security Associate<br>
<img src="assets/certs/cyberwarfare-labs.png" width="18" height="18" align="absmiddle" alt="CyberWarfare Labs logo">&nbsp; CyberWarfare Labs C3SA and Blue Team Fundamentals<br>
<img src="assets/certs/google.png" width="18" height="18" align="absmiddle" alt="Google logo">&nbsp; Google Cybersecurity Professional Certificate

#### Contact

[LinkedIn](https://www.linkedin.com/in/muhammad-abdullah-maaz-34a1273bb/) · [TryHackMe](https://tryhackme.com/p/krnlbash) · [Instagram](https://www.instagram.com/krnlbash/)
