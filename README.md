<!-- ─────────────────────────────  HEADER  ───────────────────────────── -->
<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:0B1F2A,100:0D1117&height=170&section=header&text=Low-Level%20Security%20Research&fontSize=40&fontColor=E6EDF3&fontAlignY=42&desc=kernel%20%C2%B7%20exploitation%20%C2%B7%20detection%20engineering%20%C2%B7%20embedded&descSize=16&descColor=7EE787&descAlignY=70&animation=fadeIn" alt="header" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=3000&pause=900&color=79C0FF&center=true&vCenter=true&width=760&lines=Patch+diff+%E2%86%92+root+cause+%E2%86%92+PoC+%E2%86%92+detection+rule;Writing+a+32-bit+x86+kernel+from+scratch;Breaking+binaries%2C+then+teaching+the+SIEM+to+catch+it;Reading+MAVLink+frames+off+the+air+with+an+ESP32" alt="typing" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/focus-offense_%2B_defense-0D1117?style=flat-square&labelColor=161B22&color=7EE787" />
  <img src="https://img.shields.io/badge/arch-x86_%2F_x86--64-0D1117?style=flat-square&labelColor=161B22&color=79C0FF" />
  <img src="https://img.shields.io/badge/os-Linux-0D1117?style=flat-square&labelColor=161B22&color=D2A8FF&logo=linux&logoColor=D2A8FF" />
  <img src="https://komarev.com/ghpvc/?username=KadirDuyar&label=views&color=161B22&style=flat-square" />
</p>

<br>

## `$ dmesg | head`

```text
[    0.000000] research: initializing low-level security profile
[    0.000412] cpu0: x86 / x86-64 · ring 0 ↔ ring 3 · paging · interrupts · syscalls
[    0.001337] kernel: ZeruX OS — custom 32-bit x86 kernel, own bootloader & TCP/IP stack
[    0.002048] offense: binary exploitation · kernel exploits · web · Active Directory
[    0.004096] defense: Wazuh SIEM · Sysmon telemetry · threat hunting · detection rules
[    0.008192] hw: Raspberry Pi 5 · ESP32 · nRF24L01 · CH341A · MAVLink HITL lab
[    0.016384] policy: don't just run the exploit — read the patch.
[    0.031337] research: ready.
```

Soyutlamaların altına iniyorum: **bellek düzeni, çekirdek iç yapıları, ham paketler ve donanım sinyalleri.** Bir zafiyeti yalnızca sömürmekle kalmayıp commit ve yamalar üzerinden kök nedenine kadar izliyorum; ardından aynı saldırının **nasıl tespit edileceğini ve önleneceğini** yazıyorum.

<br>

## `$ cat /proc/self/maps`

```text
address range          perm  section     focus
─────────────────────  ────  ──────────  ─────────────────────────────────────────────────
0x00000000-0x0fffffff  r-x   .kernel     Linux kernel internals · memory management · kernel exploits
0x10000000-0x1fffffff  rwx   .pwn        stack/heap exploitation · ROP · shellcode · pwntools · GDB
0x20000000-0x2fffffff  r--   .re         reverse engineering · ELF/PE internals · static & dynamic analysis
0x30000000-0x3fffffff  rw-   .offense    web exploitation · Active Directory attacks · post-exploitation
0x40000000-0x4fffffff  r--   .defense    log analysis · SIEM correlation · threat hunting · IR
0x50000000-0x5fffffff  rw-   .hw         embedded · UART · RF telemetry · UAV protocols
```

<br>

## `$ ls ~/projects`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⬢ ZeruX OS</h3>
      <img src="https://img.shields.io/badge/status-in_development-7EE787?style=flat-square&labelColor=161B22" /><br><br>
      Sıfırdan yazılmış 32-bit x86 işletim sistemi çekirdeği. Kendi bootloader'ı, syscall altyapısı, FAT32 desteği, RTL8139/8168 ağ sürücüleri ve TCP/IP yığını.<br><br>
      <code>C</code> <code>x86 Assembly</code> <code>FAT32</code> <code>TCP/IP</code>
    </td>
    <td width="50%" valign="top">
      <h3>⬢ UAV Telemetry Lab</h3>
      <img src="https://img.shields.io/badge/status-HITL_lab-D2A8FF?style=flat-square&labelColor=161B22" /><br><br>
      Raspberry Pi 5 ve ESP32 / nRF24L01 köprüsü üzerinde MAVLink telemetri güvenliği: paket enjeksiyonu senaryoları ve anomali tespiti.<br><br>
      <code>ArduPilot</code> <code>MAVLink</code> <code>ESP32</code> <code>nRF24</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⬢ AD Attack &amp; Detection Lab</h3>
      <img src="https://img.shields.io/badge/status-purple_team-79C0FF?style=flat-square&labelColor=161B22" /><br><br>
      İzole Active Directory ortamında Kerberoasting, AS-REP Roasting ve DCSync saldırılarının uygulanması ve bunlara karşı özel Wazuh korelasyon kuralları.<br><br>
      <code>Windows AD</code> <code>Wazuh</code> <code>Sysmon</code>
    </td>
    <td width="50%" valign="top">
      <h3>⬢ CyberEdu LMS</h3>
      <img src="https://img.shields.io/badge/status-live-FF7B72?style=flat-square&labelColor=161B22" /><br><br>
      Oyunlaştırılmış siber güvenlik farkındalık platformu: öğrenme yolları, XP / ilerleme sistemi ve interaktif SCORM içerikleri.<br><br>
      <code>React</code> <code>TypeScript</code> <code>Supabase</code>
    </td>
  </tr>
</table>

<br>

## `$ ./methodology --graph`

```mermaid
flowchart LR
    A[Patch / commit diff] --> B[Root cause analysis]
    B --> C[PoC on a real target]
    C --> D[Telemetry & IOCs]
    D --> E[Detection rule]
    E --> F[Write-up]
    style A fill:#161B22,stroke:#79C0FF,color:#E6EDF3
    style B fill:#161B22,stroke:#79C0FF,color:#E6EDF3
    style C fill:#161B22,stroke:#FF7B72,color:#E6EDF3
    style D fill:#161B22,stroke:#7EE787,color:#E6EDF3
    style E fill:#161B22,stroke:#7EE787,color:#E6EDF3
    style F fill:#161B22,stroke:#D2A8FF,color:#E6EDF3
```

<br>

## `$ which -a tools`

<table>
  <tr>
    <td><b><code>low-level</code></b></td>
    <td>
      <img src="https://img.shields.io/badge/C-161B22?style=flat-square&logo=c&logoColor=79C0FF" />
      <img src="https://img.shields.io/badge/C++-161B22?style=flat-square&logo=cplusplus&logoColor=79C0FF" />
      <img src="https://img.shields.io/badge/x86_Assembly-161B22?style=flat-square&logo=intel&logoColor=79C0FF" />
      <img src="https://img.shields.io/badge/Linux_Kernel-161B22?style=flat-square&logo=linux&logoColor=79C0FF" />
      <img src="https://img.shields.io/badge/GDB-161B22?style=flat-square&logo=gnu&logoColor=79C0FF" />
      <img src="https://img.shields.io/badge/pwntools-161B22?style=flat-square&logo=python&logoColor=79C0FF" />
      <img src="https://img.shields.io/badge/Ghidra-161B22?style=flat-square&logo=ghidra&logoColor=79C0FF" />
    </td>
  </tr>
  <tr>
    <td><b><code>offense</code></b></td>
    <td>
      <img src="https://img.shields.io/badge/Kali_Linux-161B22?style=flat-square&logo=kalilinux&logoColor=FF7B72" />
      <img src="https://img.shields.io/badge/Burp_Suite-161B22?style=flat-square&logo=burpsuite&logoColor=FF7B72" />
      <img src="https://img.shields.io/badge/Metasploit-161B22?style=flat-square&logo=metasploit&logoColor=FF7B72" />
      <img src="https://img.shields.io/badge/Active_Directory-161B22?style=flat-square&logo=windows&logoColor=FF7B72" />
      <img src="https://img.shields.io/badge/Scapy-161B22?style=flat-square&logo=python&logoColor=FF7B72" />
    </td>
  </tr>
  <tr>
    <td><b><code>defense</code></b></td>
    <td>
      <img src="https://img.shields.io/badge/Wazuh-161B22?style=flat-square&logo=wazuh&logoColor=7EE787" />
      <img src="https://img.shields.io/badge/Sysmon-161B22?style=flat-square&logo=windows&logoColor=7EE787" />
      <img src="https://img.shields.io/badge/Wireshark-161B22?style=flat-square&logo=wireshark&logoColor=7EE787" />
      <img src="https://img.shields.io/badge/Incident_Response-161B22?style=flat-square&logo=cisco&logoColor=7EE787" />
    </td>
  </tr>
  <tr>
    <td><b><code>hardware</code></b></td>
    <td>
      <img src="https://img.shields.io/badge/Raspberry_Pi_5-161B22?style=flat-square&logo=raspberrypi&logoColor=D2A8FF" />
      <img src="https://img.shields.io/badge/ESP32-161B22?style=flat-square&logo=espressif&logoColor=D2A8FF" />
      <img src="https://img.shields.io/badge/MAVLink-161B22?style=flat-square&logoColor=D2A8FF" />
      <img src="https://img.shields.io/badge/nRF24L01-161B22?style=flat-square&logoColor=D2A8FF" />
      <img src="https://img.shields.io/badge/UART_%2F_SPI-161B22?style=flat-square&logoColor=D2A8FF" />
    </td>
  </tr>
  <tr>
    <td><b><code>dev</code></b></td>
    <td>
      <img src="https://img.shields.io/badge/React-161B22?style=flat-square&logo=react&logoColor=E6EDF3" />
      <img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=E6EDF3" />
      <img src="https://img.shields.io/badge/Docker-161B22?style=flat-square&logo=docker&logoColor=E6EDF3" />
      <img src="https://img.shields.io/badge/Bash-161B22?style=flat-square&logo=gnubash&logoColor=E6EDF3" />
    </td>
  </tr>
</table>

<br>

## `$ cat /etc/certs`

| Sertifika / Eğitim | Alan |
| :--- | :--- |
| **CAPT** — Hackviser | Penetrasyon testi |
| **Junior SOC Analyst** | Güvenlik izleme ve olay analizi |
| **Cisco CyberOps Associate** · **CCNA 1** | Ağ ve güvenlik operasyonları |
| **CRTA** — Red Team *(devam ediyor)* | Kurumsal ağlarda red team |
| **CTF** — HackTheBox · TryHackMe · PortSwigger Academy | Pratik / lab |

<br>

## `$ top -b -n 1`

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=KadirDuyar&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&hide_title=true&bg_color=0D1117&icon_color=7EE787&text_color=C9D1D9" alt="stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=KadirDuyar&layout=compact&langs_count=6&hide_border=true&hide_title=true&bg_color=0D1117&text_color=C9D1D9" alt="languages" />
</div>

<div align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=KadirDuyar&bg_color=0D1117&color=8B949E&line=7EE787&point=79C0FF&area=true&area_color=7EE787&hide_border=true&hide_title=true" alt="activity" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KadirDuyar/KadirDuyar/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/KadirDuyar/KadirDuyar/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/KadirDuyar/KadirDuyar/output/github-snake-dark.svg" />
  </picture>
</div>

<br>

<div align="center">
  <sub><code>$ exit 0</code> — read the patch, understand the root cause, write the detection.</sub>
</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:0B1F2A,100:0D1117&height=40&section=footer" alt="footer" />
