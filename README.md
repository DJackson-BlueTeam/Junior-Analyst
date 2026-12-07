# Junior Analyst: Malware Analysis, Forensics and Detection

Hands-on malware analysis, memory forensics and incident response work by **Deshunn Jackson**, a blue-team analyst and Management Information Systems (Information Security) student at the University of Houston. All analysis was done in a dedicated home analysis lab (FLARE-VM, REMnux, pfSense); see [SOCHomeLAB](https://github.com/DJackson-BlueTeam/SOCHomeLAB).

## Skills shown

- **Static and dynamic analysis:** hashes, VirusTotal, FLOSS, PEStudio, capa, Procmon, Wireshark, host- and network-based indicators
- **Reverse engineering:** instruction mapping in Cutter, binary patching (conditional jumps), anti-debugging bypass (`IsDebuggerPresent`), .NET decompiling with dnSpy
- **Shellcode:** carving and emulation with scdbg; recovery from memory
- **Memory forensics:** Volatility
- **Malicious documents:** Excel 4.0 (XLM) macros with oledump
- **Adversary emulation:** Atomic Red Team mapped to MITRE ATT&CK

## Malware analysis reports

| # | Report | Focus |
|---|---|---|
| 1 | [SillyPutty](Malware-Analysis-Reports/1.%20Silly%20Putty/SillyPutty.md) | Trojanized PuTTY with a PowerShell payload |
| 2 | [Stage0](Malware-Analysis-Reports/2.%20Stage0/1.%20Static%20Analysis%20%28Advance%29/Malware.Stage0.md) | Advanced static analysis, CreateRemoteThread process injection |
| 3 | [SikoMode](Malware-Analysis-Reports/3.%20SikoMode/SikoMode%20-%20Process%20Injection%20%26%202nd%20Stage%20Payload%20Captured..md) | Nim malware, instruction mapping, second-stage payload |
| 4 | [Binary Patching 101](Malware-Analysis-Reports/4.%20Binary%20Patching%20101/Binary%20Patching%20101.md) | Changing execution flow by patching jumps |
| 5 | [Anti-Analysis Techniques](Malware-Analysis-Reports/5.%20AntiAnalysis/Anti-Analysis%20Technique.md) | Defeating anti-debugger checks |
| 6 | [Malicious Excel document](Malware-Analysis-Reports/6.%20XLM/MalDocs%20%20sheetForFinancial.xlsm.md) | XLM macro analysis with oledump |
| 7 | [WannaCry](Malware-Analysis-Reports/7.%20WannaCry/Wannacry.md) | Ransomware worm, EternalBlue (CVE-2017-0144) |
| 8 | [encdrive](Malware-Analysis-Reports/8.%20Encdrive/encdrive.exe.md) | .NET decompiling with dnSpy |
| 9 | [Drive.exe](Malware-Analysis-Reports/9.%20Drive.exe) | In progress |
| 10 | [NotPetya](Malware-Analysis-Reports/10.%20NotPetya) | In progress |
| – | [PowerShell scripted delivery](Malware-Analysis-Reports/PowerShell%20Script/Powershell%20Scripted%20Delivery.md) | Base64-encoded PowerShell (IEX) delivery |
| – | [Carving shellcode with scdbg](Malware-Analysis-Reports/Shellcode%20Analysis_Carving%20Shellcode%20and%20scdbg/Carving%20Shellcode%20on%20Shellcode%20Debugging.md) | Shellcode emulation |
| – | [Shellcode analysis through memory](Malware-Analysis-Reports/Shellcode%20MemoryDump/Shellcode%20Analysis%20Through%20Memory.md) | Shellcode recovered from memory |

## Memory forensics

- [Stage0 forensics with Volatility](Volatility-Forensics/1.%20Stage0Vol/Stage0%20Forensics%20%28Volatility%29.md)

## Incident reports

- [SillyPuTTY isolated detonation](Incident-Reports/1.%20SillyPuTTY%20Isolated%20Detonation.md)
- [SikoMode](Incident-Reports/2.%20SikoMode.md)

## Atomic Red Team

- [T1033: System Owner/User Discovery](Atomic%20Red%20Team/Atomic%20Red%20Team%20%20-%20T1033/Atomic%20Red%20Team%20-%20T1033.md)
- [T1547.001: Registry Run Keys and Startup Folder](Atomic%20Red%20Team/Atomic%20Red%20Team%20-%20T1547.001/Atomic%20Red%20Team%20T1547.001%20Boot%20or%20Logon%20AutoStart%20Execution%20%28Registry%20Run%20Keys%20%26%20Startup%20Folder%29.md)

## Blue Team Labs Online investigations

- [Insider Brett](BLTO-Lab-Investigations/Easy/Incident%20Response/Insider%20Brett/INSIDER%20BRETT.md) · [Patient Z-ero](BLTO-Lab-Investigations/Easy/Incident%20Response/PATIENT%20Z-ERO/PATIENT%20Z-ERO.md) (incident response)
- [Cyber Punk](BLTO-Lab-Investigations/Easy/Reverse%20Engineering/CyberPunk/Cyber%20Punk.md) (reverse engineering)
- [Fun Games](BLTO-Lab-Investigations/Easy/Security-Operations/FunGames/Fun%20Games.md) (security operations)
- More BTLO write-ups: [BlueTeamLab.Investigations-Write-Ups](https://github.com/DJackson-BlueTeam/BlueTeamLab.Investigations-Write-Ups)

## Note

This repository holds write-ups and screenshots only. No malware samples are stored here.

## More of my work

- [SOC Level 1 portfolio](https://github.com/DJackson-BlueTeam/Portfolio): Splunk, ELK, Wireshark, Windows and Linux threat detection, SOC challenges
- [SOC home lab build](https://github.com/DJackson-BlueTeam/SOCHomeLAB): pfSense, FLARE-VM, REMnux, Wazuh
