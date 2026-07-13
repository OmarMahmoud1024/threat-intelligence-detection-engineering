# Threat Intelligence & Detection Engineering

Two projects from *Cyberdefense and Cyberintelligence: Cybersecurity Techniques* (UPB), covering both sides of the detection problem: analyzing how a real advanced persistent threat operates, and building the detection/response tooling that would catch it.

## Skills demonstrated

| Area | Tools / Technologies | Project |
|---|---|---|
| Threat intelligence & APT analysis | MITRE ATT&CK mapping, IOC extraction, malware/TTP research | [`turla-apt-threat-intel-report`](turla-apt-threat-intel-report) |
| Attack recreation & red teaming | Phishing delivery, C2 simulation, environment setup | [`turla-apt-threat-intel-report`](turla-apt-threat-intel-report) |
| Intrusion detection | Snort, SDN topology emulation (Mininet), pcap analysis | [`mininet-ids-malware-detection`](mininet-ids-malware-detection) |
| Network defense | iptables filtering, incident response workflow | [`mininet-ids-malware-detection`](mininet-ids-malware-detection) |

## Projects

- **[turla-apt-threat-intel-report](turla-apt-threat-intel-report)** — A full threat intelligence report on Turla/Snake/Uroburos, a Russia-aligned APT active since the mid-1990s: attribution, historical campaign timeline (CENTCOM, Finnish MFA, RUAG, German Federal Foreign Office), MITRE ATT&CK-mapped TTPs, IOCs, malware toolset, and a lab recreation of the attack chain (phishing delivery through C2), plus a review of recent peer-reviewed APT-detection research. Group project.
- **[mininet-ids-malware-detection](mininet-ids-malware-detection)** — Deployed a Snort IDS inside an emulated network topology (Mininet), detected a live malware download over a custom port in real time, captured the traffic for forensic pcap analysis, then wrote and verified an `iptables` rule that blocked the malicious host.
