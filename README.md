# Basic Network Scanning with Nmap

## Objective
The objective of this project is to perform basic network scanning using Nmap to identify open ports and running services.

## Tools Used
- Nmap
- Windows Command Prompt

## Commands Used

### Discover Live Hosts
```bash
nmap -sn 192.168.1.0/24
```

### Scan Open Ports
```bash
nmap 192.168.1.10
```

### Service Version Detection
```bash
nmap -sV 192.168.1.10
```

### Aggressive Scan
```bash
nmap -A 192.168.1.10
```

## Findings

| Port | Service | Description |
|------|----------|-------------|
| 135 | msrpc | Microsoft Remote Procedure Call |
| 139 | netbios-ssn | Windows File Sharing |
| 445 | microsoft-ds | SMB Service |

## Demo Video

🎥 Watch the demo video here:

[Click to View Demo Video](https://github.com/mahisurani06/OIBSIP_basic-nmap-scan/blob/main/demo.mp4)

## Conclusion
Successfully performed network scanning using Nmap and identified open ports and running services on the target machine.

## Learning Outcomes
- Learned how to use Nmap
- Understood open ports and services
- Learned basic network reconnaissance

##  Author

Mahi Surani

GitHub: https://github.com/mahisurani06

LinkedIn: https://www.linkedin.com/in/mahi-surani-9bab5333b/

