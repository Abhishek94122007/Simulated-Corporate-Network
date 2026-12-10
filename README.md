# Penetration Test Report – Simulated Corporate Network

## Files
- `Corporate_Network_Penetration_Test_Report.docx`: editable report
- `Corporate_Network_Penetration_Test_Report.pdf`: PDF report
- `evidence/`: templates to replace with genuine lab evidence
- `appendices/`: evidence checklist

## Critical note
This is a model academic report. No VM was accessed, scanned, or exploited during its preparation. Example outputs and findings are illustrative. Replace them with genuine evidence from your own isolated lab before claiming they were observed.

## Safe lab setup
1. Create a tester VM and a Metasploitable 2 VM.
2. Put both on a Host-only network. Never use Bridged networking.
3. Take a target VM snapshot.
4. Confirm the target address from its console using `ip addr`.
5. Only test the IP assigned to your own vulnerable VM.

## Basic authorised discovery
```bash
ping -c 2 <LAB_TARGET_IP>
nmap -sV --top-ports 1000 -oN evidence/nmap-services.txt <LAB_TARGET_IP>
nmap -sV -p 21,22,23,25,80,139,445,3306,5432 <LAB_TARGET_IP> -oN evidence/nmap-focused.txt
```

## Final submission checklist
- Replace example IP with actual lab address.
- Add real screenshots and outputs for each finding.
- Confirm exact versions before calling a vulnerability confirmed.
- Recalculate CVSS v3.1 based on actual conditions.
- If a test cannot be reproduced, mark it suspected or remove it.
- Keep all activity inside the isolated VM network.

## Run status
This is a report package, not an automated scanner. No VM testing or exploitation was performed by the document-generation process.
