# basic-firewall-rules
# 🛡️ Windows Firewall Configuration and Testing Exercise

This repository documents a practical exercise performed to understand and verify local firewall behavior using Windows PowerShell and the Windows Defender Firewall with Advanced Security GUI.

## Objective
To add a rule blocking inbound traffic on a specific port (Telnet port 23), test the rule's effectiveness, and then safely remove the rule to restore the original system state.

## Summary of Steps & Results

1.  **Tool Used:** Windows PowerShell (Administrator) and Windows Defender Firewall GUI.
2.  **Rule Added:** An **Inbound** firewall rule was created to **Block** TCP traffic on port **23** (Telnet).
3.  **Testing Command:** `Test-NetConnection -ComputerName localhost -Port 23`
4.  **Result Verification:** The test generated a connection failure error, confirming the firewall rule was active and successfully **blocking** the connection attempt as intended.
5.  **Clean-up:** The test block rule was successfully removed to ensure normal system operation.

## Key Learning
Firewalls enforce security policies by sequentially processing rules. The test confirmed that a **DENY/BLOCK** rule takes precedence, immediately stopping network traffic that matches its criteria and preventing the connection from being established.
