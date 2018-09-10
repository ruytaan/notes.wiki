@echo off
set mypath=C:\TempAudit
mkdir %mypath% > nul
SecEdit /export /cfg %mypath%\cfg.txt > nul
:: Adit Account Logon Events
find "AuditAccountLogon" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Adit Account Logon Events: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditAccountLogon" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Adit Account Logon Events: Success ^& Failure [ PASS ]
		) else (
			echo Adit Account Logon Events: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit Account Management'
find "AuditAccountManage" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Account Management: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditAccountManage" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Account Management: Success ^& Failure [ PASS ]
		) else (
			echo Audit Account Management: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit Directory Service Access
find "AuditDSAccess" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Directory Service Access: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditDSAccess" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Directory Service Access: Success ^& Failure [ PASS ]
		) else (
			echo Audit Directory Service Access: Success ^& Failure [ FALSE ]
		)
	)
) 


:: Audit Logon Events
find "AuditLogonEvents" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Logon Events: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditLogonEvents" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Logon Events: Success ^& Failure [ PASS ]
		) else (
			echo Audit Logon Events: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit Object Access
find "AuditObjectAccess" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Object Access: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditObjectAccess" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Object Access: Success ^& Failure [ PASS ]
		) else (
			echo Audit Object Access: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit Policy Change
find "AuditPolicyChange" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Policy Change: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditPolicyChange" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Policy Change: Success ^& Failure [ PASS ]
		) else (
			echo Audit Policy Change: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit Privilege Use
find "AuditPrivilegeUse" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Privilege Use: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditPrivilegeUse" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Privilege Use: Success ^& Failure [ PASS ]
		) else (
			echo Audit Privilege Use: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit Process Tracking
find "AuditProcessTracking" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit Process Tracking: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditProcessTracking" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit Process Tracking: Success ^& Failure [ PASS ]
		) else (
			echo Audit Process Tracking: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit System Events
find "AuditSystemEvents" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit System Events: Success ^& Failure [ FALSE ]
)else (
	for /F "tokens=2 delims==" %%a in ('find "AuditSystemEvents" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 3 (
			echo Audit System Events: Success ^& Failure [ PASS ]
		) else (
			echo Audit System Events: Success ^& Failure [ FALSE ]
		)
	) 
)

:: Audit: Audit the use of Backup and Restore privilege
find "MACHINE\System\CurrentControlSet\Control\Lsa\FullPrivilegeAuditing" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit: Audit the use of Backup and Restore privilege: Enabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\System\CurrentControlSet\Control\Lsa\FullPrivilegeAuditing" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 1 (
			echo Audit: Audit the use of Backup and Restore privilege: Enabled [ PASS ]
		) else (
			echo Audit: Audit the use of Backup and Restore privilege: Enabled [ FALSE ]
		)
	)
)
:: Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings
find "MACHINE\System\CurrentControlSet\Control\Lsa\SCENoApplyLegacyAuditPolicy" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Audit: Force audit policy subcategory settings ^(Windows Vista or later^) to override audit policy category settings: Enabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\System\CurrentControlSet\Control\Lsa\SCENoApplyLegacyAuditPolicy" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 1 (
			echo Audit: Force audit policy subcategory settings ^(Windows Vista or later^) to override audit policy category settings: Enabled [ PASS ]
		) else (
			echo Audit: Force audit policy subcategory settings ^(Windows Vista or later^) to override audit policy category settings: Enabled [ FALSE ]
		)
	)
)
::Devices: Allow undock without having to log on 
find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\UndockWithoutLogon" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Devices: Allow undock without having to log on: Disabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\UndockWithoutLogon" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 0 (
			echo Devices: Allow undock without having to log on: Disabled [ PASS ]
		) else (
			echo Devices: Allow undock without having to log on: Disabled [ FALSE ]
		)
	)
)
::Devices: Allowed to format and eject removable media
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\AllocateDASD" "C:\TempAudit\cfg.txt" > nul 
if %ERRORLEVEL% NEQ 0 (
	echo Devices: Allowed to format and eject removable media: Administrator [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\AllocateDASD" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ "0" (
			echo Devices: Allowed to format and eject removable media: Administrator [ PASS ]
		) else (
			echo Devices: Allowed to format and eject removable media: Administrator [ FALSE ]
		)
	)
)
::Devices: Prevent users from installing printer drivers
find "MACHINE\System\CurrentControlSet\Control\Print\Providers\LanMan Print Services\Servers\AddPrinterDrivers" "C:\TempAudit\cfg.txt" > nul 
if %ERRORLEVEL% NEQ 0 (
	echo Devices: Prevent users from installing printer drivers: Enabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\System\CurrentControlSet\Control\Print\Providers\LanMan Print Services\Servers\AddPrinterDrivers" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 1 (
			echo Devices: Prevent users from installing printer drivers: Enabled [ PASS ]
		) else (
			echo Devices: Prevent users from installing printer drivers: Enabled [ FALSE ]
		)
	)
)
::Devices: Restrict CD-ROM access to locally logged-on user only
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\AllocateCDRoms" "C:\TempAudit\cfg.txt" > nul 
if %ERRORLEVEL% NEQ 0 (
	echo Devices: Restrict CD-ROM access to locally logged-on user only: Enabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\AllocateCDRoms" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ "1" (
			echo Devices: Restrict CD-ROM access to locally logged-on user only: Enabled [ PASS ]
		) else (
			echo Devices: Restrict CD-ROM access to locally logged-on user only: Enabled [ FALSE ]
		)
	)
)
::Devices: Restrict floppy access to locally logged-on user only
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\AllocateFloppies" "C:\TempAudit\cfg.txt" > nul 
if %ERRORLEVEL% NEQ 0 (
	echo Devices: Restrict floppy access to locally logged-on user only: Enabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\AllocateFloppies" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ "1" (
			echo Devices: Restrict floppy access to locally logged-on user only: Enabled [ PASS ]
		) else (
			echo Devices: Restrict floppy access to locally logged-on user only: Enabled [ FALSE ]
		)
	)
)
::Domain member: Digitally encrypt or sign secure channel data (always)
find "MACHINE\System\CurrentControlSet\Services\Netlogon\Parameters\RequireSignOrSeal" "C:\TempAudit\cfg.txt" > nul 
if %ERRORLEVEL% NEQ 0 (
	echo Domain member: Digitally encrypt or sign secure channel data ^(always^): Disabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\System\CurrentControlSet\Services\Netlogon\Parameters\RequireSignOrSeal" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 0 (
			echo Domain member: Digitally encrypt or sign secure channel data ^(always^): Disabled [ PASS ]
		) else (
			echo Domain member: Digitally encrypt or sign secure channel data ^(always^): Disabled [ FALSE ]
		)
	)
)
::Interactive logon: Do not display last user name
find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\DontDisplayLastUserName" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Do not display last user name : Enabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\DontDisplayLastUserName" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 1 (
			echo Interactive logon: Do not display last user name : Enabled [ PASS ]
		) else (
			echo Interactive logon: Do not display last user name : Enabled [ FALSE ]
		)
	)
)
::Interactive logon: Do not require CTRL+ALT+DEL
find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\DisableCAD" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Do not require CTRL+ALT+DEL: Disabled [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\DisableCAD" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 0 (
			echo Interactive logon: Do not require CTRL+ALT+DEL: Disabled [ PASS ]
		) else (
			echo Interactive logon: Do not require CTRL+ALT+DEL: Disabled [ FALSE ]
		)
	)
)
::Interactive logon: Message text for users attempting to log on
find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\LegalNoticeCaption" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Message text for users attempting to log on "TECHCOMBANK" [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\LegalNoticeCaption" "C:\TempAudit\cfg.txt" ') DO ( 
		if %%a NEQ "" (
			echo Interactive logon: Message text for users attempting to log on "TECHCOMBANK" [ PASS ]
		) else (
			echo Interactive logon: Message text for users attempting to log on "TECHCOMBANK" [ FALSE ]
		)
	)
)
::Interactive logon: Message title for users attempting to log on
find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\LegalNoticeText" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Message title for users attempting to log on: "Warning!" [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\LegalNoticeCaption" "C:\TempAudit\cfg.txt" ') DO ( 
		if %%a NEQ "" (
			echo Interactive logon: Message title for users attempting to log on: "Warning!" [ PASS ]
		) else (
			echo Interactive logon: Message title for users attempting to log on: "Warning!" [ FALSE ]
		)
	)
)
::Interactive logon: Number of previous logons to cache (in case domain controller is not available)
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\CachedLogonsCount" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Number of previous logons to cache ^(in case domain controller is not available^) :30 [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\CachedLogonsCount" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ "30" (
			echo Interactive logon: Number of previous logons to cache ^(in case domain controller is not available^) :30 [ PASS ]
		) else (
			echo Interactive logon: Number of previous logons to cache ^(in case domain controller is not available^) :30 [ FALSE ]
		)
	)
)

::Interactive logon: Prompt user to change password before expiration
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\PasswordExpiryWarning" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Prompt user to change password before expiration : 5 [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\PasswordExpiryWarning" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 5 (
			echo Interactive logon: Prompt user to change password before expiration : 5 [ PASS ]
		) else (
			echo Interactive logon: Prompt user to change password before expiration : 5 [ FALSE ]
		)
	)
)
::Interactive logon: Require Domain Controller authentication to unlock workstation
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\ForceUnlockLogon" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Require Domain Controller authentication to unlock workstation : Enabled for Member N/A for Standalone [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\ForceUnlockLogon" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ 1 (
			echo Interactive logon: Require Domain Controller authentication to unlock workstation : Enabled for Member N/A for Standalone [ PASS ]
		) else (
			echo Interactive logon: Require Domain Controller authentication to unlock workstation : Enabled for Member N/A for Standalone [ FALSE ]
		)
	)
)
::Interactive logon: Smart card removal behavior
find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\ScRemoveOption" "C:\TempAudit\cfg.txt" > nul
if %ERRORLEVEL% NEQ 0 (
	echo Interactive logon: Smart card removal behavior: Lock Workstation [ FALSE ]
)else (
	for /F "tokens=2 delims=," %%a in ('find "MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\ScRemoveOption" "C:\TempAudit\cfg.txt"') DO ( 
		if %%a equ "1" (
			echo Interactive logon: Smart card removal behavior: Lock Workstation [ PASS ]
		) else (
			echo Interactive logon: Smart card removal behavior: Lock Workstation [ FALSE ]
		)
	)
)
pause