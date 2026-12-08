<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050b14,40:0b2233,100:0e7490&height=230&section=header&text=KAEVEX&fontSize=92&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Cybersecurity%20products%20that%20have%20to%20prove%20themselves&descAlignY=58&descSize=18" width="100%" alt="Kaevex" />

<a href="https://github.com/kaevexsec">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&pause=1000&color=22D3EE&center=true&vCenter=true&width=980&lines=As+penetration+testing+advanced+security%2C+we+advance+yours;As+there+is+vibe+hacking%2C+there+will+be+vibe+security;We+build+the+tools+that+make+the+second+idea+real;Antivirus+%C2%B7+Sandbox+%C2%B7+Connection+request+control" alt="Kaevex" />
</a>

<br/>

<img src="https://img.shields.io/badge/Focus-Endpoint%20%26%20Data%20Security-22d3ee?style=for-the-badge&labelColor=050b14" />
<img src="https://img.shields.io/badge/Built%20in-C%20%26%20Go-0e7490?style=for-the-badge&labelColor=050b14" />
<img src="https://img.shields.io/badge/License-MIT-67e8f9?style=for-the-badge&labelColor=050b14" />
<img src="https://img.shields.io/badge/Status-Actively%20developed-0891b2?style=for-the-badge&labelColor=050b14" />

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=kaevexsec&style=flat-square&color=0e7490&label=visitors" />

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:050b14,50:0e7490,100:050b14&height=3&width=100%25" width="100%" />

<div align="center">

**The shift nobody announced · Two words, one idea · What we ship · How we work · What we refuse · The stack · Roadmap**

</div>

## The shift nobody announced

For as long as anyone has shipped software, security work has been paced by human attention. A person read the code. A person wrote the test. A person found the flaw, wrote the exploit, filed the ticket, and somebody fixed it a few weeks later, if the sprint allowed.

That pacing is gone.

Models now write production code in the time it used to take to open an editor, and models write attacks in about the same amount of time. The bottleneck moved, and it did not move where most of the industry expected. Finding a problem was never the scarce resource, and it is less scarce every month. The scarce resource is proof: showing that the thing in front of you does what it claims, that it stops what it claims to stop, and that it keeps doing it when the network is hostile, the disk is full and the operator is tired.

Kaevex is built for that bottleneck. We are a cybersecurity products company, and everything we publish is meant to survive a question rather than end a conversation.

## Two words, one idea

**Vibe hacking** is what happens when the model writes the attack and the operator never reads it. The exploit lands, or it does not, and either way the person in the chair cannot explain why. It is speed without understanding, and it works often enough to be dangerous.

**Vibe security** is the other half of that sentence, and it is the half that costs something. The model writes the defense, and the operator has to be able to show you the evidence: the test that failed before the fix, the log line that proves the control fired, the checksum that proves the artifact is the one we built, the sentence in the documentation that admits what the tool does not do yet.

We are not against the vibes. We are against shipping them unverified.

> As penetration testing advanced security, we advance yours.
> As there is vibe hacking, there will be vibe security.

That is the whole thesis. Two sentences, one company.

## As penetration testing advanced security, we advance yours

Penetration testing changed this industry by making one specific demand: stop telling me you are secure, show me. It turned a feeling into a report with reproduction steps and a timestamp. That demand is why firewalls got tuned, why patches actually shipped, why "we have never been breached" stopped working as an argument in a board meeting.

We make the same demand of ourselves, one step further along the road. Not only show me the weakness, show me the control that answers it. Not only that the tool runs, that it fails closed when it cannot do its job. Not only that the feature exists, that its limits are written down next to it in the same size font.

The industry spent twenty years learning to attack well. We are spending the next twenty making defense just as legible, and just as fast.

## What we ship

<table>
<tr>
<td width="50%" valign="top">

### lockswap

**Rotate the lock on encrypted data without decrypting and re-encrypting it.**

Every organization inherits files nobody can re-key: wrapped with RSA, protected by a passphrase, sealed in an OpenSSL format that stopped meeting policy years ago. Changing those locks usually means a re-encryption project measured in terabytes and weekends.

lockswap changes the lock, not the data. It reads the existing lock, applies a new one, verifies the result, and only then lets you delete the old copy.

- **Rotate without re-encrypting.** Data is sealed once under a data key, so a new lock re-wraps 32 bytes instead of rewriting the files.
- **Data stays byte-identical.** Blocks are authenticated separately from the locks, so a swap leaves the payload provably untouched.
- **Post-quantum where it matters.** Hybrid X25519 + ML-KEM-768 (FIPS 203) with HKDF-SHA256, so if either half weakens the other still holds the key.
- **Legacy locks read in.** RSA-OAEP-SHA256 and PBKDF2 passphrases are the starting point, not a blocker.
- **Verify, then delete.** The result is checked before the original is touched, with rollback for a staged migration.

**Nothing to install but the binary.** Pure Go, standard library only, zero dependencies, and the installers check the SHA-256 before they write anything.

**Honest by policy.** A per-file envelope format, so it rotates file locks rather than disk volumes, databases or TLS. Not independently audited. Test the full flow on a copy of your data before the first real run.

[**Repository**](https://github.com/kaevexsec/lockswap) · [**Releases**](https://github.com/kaevexsec/lockswap/releases)

</td>
<td width="50%" valign="top">

### Kaevex Security Platform

**Endpoint protection for Windows fleets, built to hold on the day everything else has a bad one.**

Every endpoint product looks the same in a demo. The difference shows up when a connection nobody approved leaves the building, when an unsigned binary asks for the host, or when a shared drive starts being rewritten faster than the backup can follow.

Kaevex is the control layer for that day: native on Windows endpoints and servers, seeing what is actually happening on the machine and stopping what should not be, instead of filing a report about it afterwards.

- **Connection control.** Decide what leaves the machine.
- **Contained execution.** Run untrusted code inside a boundary it cannot leave.
- **Ransom detection.** Watch the writes that matter, with snapshots you can request.
- **CVE inventory.** Know what is installed before the advisory is public.
- **One operations view.** The state of the machine, not the state of the brochure.

**Native by design.** A single Windows application, with no Python, JVM or .NET runtime to install, patch or trust.

**Honest by policy.** Review builds ship with their limits written down, and any engine that is not connected yet is named as such. Read the limits before you trust the control.

[**Platform repository**](https://github.com/Mohamed2007Sarhan/kaevex)

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:050b14,50:0e7490,100:050b14&height=3&width=100%25" width="100%" />

## How we work

**1. Evidence over adjectives.** A claim without a command that reproduces it is marketing, and we try to keep marketing out of our repositories. If a README says a control works, there is a test, a log or a screenshot behind it.

**2. Fail closed.** When a component cannot do its job, it says so and stops. A security tool that silently degrades into decoration is worse than no tool, because it buys trust it has not earned.

**3. Small surface, sharp edges.** Standard library first. Few dependencies, and the ones we take get read. Every dependency is code we are asking you to trust on our word.

**4. Write down the limits.** Every product page carries a section on what is not implemented. That section is not an apology. It is the most useful page in the repository.

**5. Reproducible by a stranger.** Someone who has never met us should be able to clone, build and verify a release on a clean machine, and get the same checksum we published.

**6. Speed with a paper trail.** We use models in our own work, heavily. We also insist that every artifact they help produce carries the same review, the same test and the same signature as anything written by hand.

```mermaid
flowchart LR
    A[Threat model] --> B[Build the control]
    B --> C[Break it on purpose]
    C --> D{Evidence?}
    D -- no --> B
    D -- yes --> E[Document the limits]
    E --> F[Sign and publish]
    F --> G[Watch it in the field]
    G --> A
```

## What we will not do

- We will not ship a badge that implies a certification we do not hold.
- We will not call something enterprise grade because it compiles.
- We will not run a scan against infrastructure we were not invited to test, and we will not help anyone else do it.
- We will not bury a limitation in a footnote, or move it to a "known issues" page nobody opens.
- We will not describe a demo as a deployment.
- We will not pretend that a fast answer is the same thing as a correct one.

## The stack

<div align="center">

<img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" />
<img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />

</div>

## Roadmap

| Track | Now | Next |
| :--- | :--- | :--- |
| lockswap | Hybrid post-quantum lock rotation, signed releases, verified installers | Key custody guidance, fleet-scale rotation, audit export |
| Platform | Connection control, sandboxing, ransom monitoring, CVE inventory | Per-engine health, validated builds, published test harness |
| Research | Threat notes and honest write-ups of what we broke | Reproducible labs anyone can run at home |
| Tooling | Release verification and checksum tooling | Open schemas so other teams can verify our output themselves |

## Build with us

Every repository here carries its own build instructions and its own list of what is unfinished. Start there.

If something breaks, open an issue with the version, the platform, the exact command and what you expected. If you find a security problem, do not open a public issue for it. Write to us through the contact on the repository you found it in, and give us a chance to fix it before it becomes a headline.

If you are building defenses in the same weather we are, we would like to hear how you are proving them.

<br/>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=67E8F9&center=true&vCenter=true&width=820&lines=Trust+is+not+a+feature+flag.;Verify+everything.+Especially+us." alt="Kaevex" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e7490,60:0b2233,100:050b14&height=180&section=footer&text=KAEVEX&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=62&desc=Cybersecurity%20products%20that%20have%20to%20prove%20themselves&descAlignY=80&descSize=14" width="100%" />

<sub>© 2026 Kaevex · Built to be questioned.</sub>

</div>
