# CIS3367 Wiki

This Wiki details code and lab projects used at different points in CIS3367.

## Examining Some NTFS Features and Functions

Encrypting File System (EFS) to encrypt a file ...
Use ntfstool to examine

## WDAC, AppLocker, and LOLBINs

In the Windows Defender Application Control (WDAC) lab you configure AppLocker to only allow execution of applications signed with one of Microsoft's certificates. After confirming that code not signed with the specific Microsoft certificate will be blocked from execution you then use a LOLBIN technique to execute an unsigned DLL.

## Honey Tokens, Auditing, and a Bypass

In the Honey Token and Auditing lab you created a honey token file that no legitimate user would access but that would appeal to an intruder. You then created auditing rules to log any access to the honey token file, confirming that any attempts to view, copy, or otherwise access the file generates a Windows Event Log entry. You then use the ntfstools application to view the contents of the file directly from disk, bypassing the Windows file system API calls and therefore not generating any Windows Event Log entries.

## Linux 64-bit Buffer Overflow Exploit on a setuid root File