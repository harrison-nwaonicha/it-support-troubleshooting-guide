# IT Support Troubleshooting Guide

Practical checks for printer, VPN, account and network problems.

## About this guide

This guide collects the first checks I use in IT support. It is based on my experience supporting Windows users, printers, VPN access, Remote Desktop and day to day networking.

The order matters. I confirm the problem, check the simple causes first, change one thing at a time and test after each change.

## My approach

1. Ask what changed and when it last worked.
2. Check power, cables, sign in state and error messages.
3. Test with one known good device, account or connection.
4. Change one thing at a time.
5. Confirm the fix with the user and record what worked.

## Printer problems

- Confirm the printer is on, has paper and shows no error.
- Check the correct printer is selected.
- Clear stuck jobs from the print queue.
- Print a test page from the printer itself.
- Check the network or USB connection.
- Restart the print spooler service where appropriate.
- Reinstall or update the driver if the queue keeps failing.
- Test from another computer to see if the fault follows the user or the printer.

## VPN problems

- Confirm the user has a working internet connection first.
- Check the username, password and any sign in prompt.
- Confirm the VPN client is up to date and the correct profile is selected.
- Check the device date and time are correct.
- Test on another network if possible, such as a phone hotspot.
- Note the exact error message and the time it appeared.
- After connecting, test one internal service at a time.

## Account and sign in problems

- Confirm the correct username and domain are being used.
- Check Caps Lock and keyboard layout.
- Check if the account is locked or the password has expired in Active Directory.
- Confirm group membership where access depends on a group.
- Test sign in on another device to separate account and device faults.
- Reset the password only after identity checks, following local policy.

## Network problems

- Check Wi-Fi or cable connection and signal strength.
- Confirm the device has an IP address, gateway and DNS servers.
- Test a local service first, then an internet site.
- Restart the device or reconnect to Wi-Fi.
- Check for a duplicate IP address or a wrong VLAN.
- Test with a cable to rule out wireless problems.
- Record the IP address, gateway, DNS and exact error for escalation.

## Remote Desktop problems

- Confirm the remote computer is on and connected.
- Check the correct computer name or IP address is used.
- Confirm Remote Desktop is enabled and the user has permission.
- Test VPN connection before testing Remote Desktop.
- Check firewall rules on the remote device.

## Windows and Office problems

- Restart the app, then restart the computer if needed.
- Check for Windows and Office updates.
- Test with a new document to rule out a damaged file.
- Check storage space and user profile problems.
- Note the exact error message before reinstalling anything.

## What I record for escalation

- User, device and location.
- Exact error message and time.
- What changed and when it last worked.
- Checks already done and results.
- Impact: one user, a team or a whole site.

## Skills shown

IT support, Windows, Windows Server, Active Directory, VPN, Remote Desktop, printers, TCP/IP, networking and structured troubleshooting.

## About the author

Harrison Nwaonicha is a QA Tester and IT Support professional in Doncaster, UK. He is CompTIA Network+ certified and holds a first class BSc in Computer Engineering.

LinkedIn: [Harrison Nwaonicha](https://uk.linkedin.com/in/harrison-nwaonicha)
