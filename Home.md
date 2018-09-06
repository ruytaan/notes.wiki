@echo off
echo "Setting up Advanced Audit Policy Configuration"

rem ++++++++++++++++++++++++++++++++++++++++++++
echo "Category: Account Logon"
auditpol /set /SubCategory:"Credential Validation" /success:enable /failure:enable
auditpol /set /SubCategory:"Kerberos Authentication Service" /success:disable /failure:disable
auditpol /set /SubCategory:"Kerberos Service Ticket Operations" /success:disable /failure:disable
auditpol /set /SubCategory:"Other Account Logon Events" /success:disable /failure:disable

echo "Category: Account Management"
auditpol /set /SubCategory:"Application Group Management" /success:disable /failure:disable
auditpol /set /SubCategory:"Computer Account Management" /success:enable /failure:enable
auditpol /set /SubCategory:"Distribution Group Management" /success:disable /failure:disable
auditpol /set /SubCategory:"Other Account Management Events" /success:enable /failure:enable
auditpol /set /SubCategory:"Security Group Management" /success:enable /failure:enable
auditpol /set /SubCategory:"User Account Management" /success:enable /failure:enable

echo "Category: Detailed Tracking"
auditpol /set /SubCategory:"DPAPI Activity" /success:disable /failure:disable
auditpol /set /SubCategory:"Process Creation" /success:enable /failure:disable
auditpol /set /SubCategory:"Process Termination" /success:disable /failure:disable
auditpol /set /SubCategory:"RPC Events" /success:disable /failure:disable

echo "Category: DS Access"
auditpol /set /SubCategory:"Detailed Directory Service Replication" /success:disable /failure:disable
auditpol /set /SubCategory:"Directory Service Access" /success:enable /failure:enable
auditpol /set /SubCategory:"Directory Service Changes" /success:enable /failure:enable
auditpol /set /SubCategory:"Directory Service Replication" /success:disable /failure:disable

echo "Category: Logon/Logoff"
auditpol /set /SubCategory:"Account Lockout" /success:disable /failure:disable
auditpol /set /SubCategory:"IPsec Extended Mode" /success:disable /failure:disable
auditpol /set /SubCategory:"IPsec Main Mode" /success:disable /failure:disable
auditpol /set /SubCategory:"IPsec Quick Mode" /success:disable /failure:disable
auditpol /set /SubCategory:"Logoff" /success:enable /failure:disable
auditpol /set /SubCategory:"Logon" /success:enable /failure:enable
auditpol /set /SubCategory:"Network Policy Server" /success:disable /failure:disable
auditpol /set /SubCategory:"Other Logon/Logoff Events" /success:disable /failure:disable
auditpol /set /SubCategory:"Special Logon" /success:enable /failure:disable

rem *********************
echo "Category: Object Access"
auditpol /set /SubCategory:"Application Generated" /success:disable /failure:disable
auditpol /set /SubCategory:"Certification Services" /success:disable /failure:disable
auditpol /set /SubCategory:"Detailed File Share" /success:disable /failure:disable
auditpol /set /SubCategory:"File Share" /success:disable /failure:disable
auditpol /set /SubCategory:"File System" /success:disable /failure:disable
auditpol /set /SubCategory:"Filtering Platform Packet Drop" /success:disable /failure:disable
auditpol /set /SubCategory:"Filtering Platform Connection" /success:disable /failure:disable
auditpol /set /SubCategory:"Handle Manipulation" /success:disable /failure:disable
auditpol /set /SubCategory:"Kernel Object" /success:disable /failure:disable
auditpol /set /SubCategory:"Other Object Access Events" /success:disable /failure:disable
auditpol /set /SubCategory:"Registry" /success:disable /failure:disable
auditpol /set /SubCategory:"SAM" /success:disable /failure:disable

echo "Category: Policy Change"
auditpol /set /SubCategory:"Audit Policy Change" /success:enable /failure:enable
auditpol /set /SubCategory:"Authentication Policy Change" /success:enable /failure:disable
auditpol /set /SubCategory:"Authorization Policy Change" /success:disable /failure:disable
auditpol /set /SubCategory:"Filtering Platform Policy Change" /success:disable /failure:disable
auditpol /set /SubCategory:"MPSSVC Rule-Level Policy Change" /success:disable /failure:disable
auditpol /set /SubCategory:"Other Policy Change Events" /success:disable /failure:disable

echo "Category: Privilege Use"
auditpol /set /SubCategory:"Non Sensitive Privilege Use" /success:disable /failure:disable
auditpol /set /SubCategory:"Other Privilege Use Events" /success:disable /failure:disable
auditpol /set /SubCategory:"Sensitive Privilege Use" /success:enable /failure:enable

echo "Category: SYSTEM"
auditpol /set /SubCategory:"IPsec Driver" /success:enable /failure:enable
auditpol /set /SubCategory:"Other System Events" /success:disable /failure:disable
auditpol /set /SubCategory:"Security State Change" /success:enable /failure:enable
auditpol /set /SubCategory:"Security System Extension" /success:enable /failure:enable
auditpol /set /SubCategory:"System Integrity" /success:enable /failure:enable

exit
