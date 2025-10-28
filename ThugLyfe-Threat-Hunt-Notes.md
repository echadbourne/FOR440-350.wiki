## Post Deployment:

`net accounts` 

Suspicious Accounts:
- Administators
- SYSTEM_SERVICE

`Get-ScheduledTask`

Investigate Scheduled Tasks with no task path 

<img width="963" height="374" alt="Screenshot 2025-10-26 at 1 36 47 PM" src="https://github.com/user-attachments/assets/0bb94738-1dae-41e3-8d6a-bf01806774f9" />

The task was created not too long ago

<img width="695" height="366" alt="Screenshot 2025-10-27 at 2 35 04 PM" src="https://github.com/user-attachments/assets/edf9a734-3612-4613-b703-21bd49b110d5" />

When it triggers it calls an unknown svchost.exe

<img width="760" height="133" alt="Screenshot 2025-10-27 at 2 36 43 PM" src="https://github.com/user-attachments/assets/43af6889-1f62-4cfc-a486-5b2a20b69b84" />


`Get-ChildItem -Path c:\users\public -file -recurse`

Investigate suspicious files

<img width="650" height="266" alt="Screenshot 2025-10-26 at 1 48 25 PM" src="https://github.com/user-attachments/assets/4703b2d5-1f0e-4627-acce-0ff1bcee2c6a" />

svchost.exe from suspicious task

<img width="760" height="133" alt="Screenshot 2025-10-27 at 2 36 43 PM" src="https://github.com/user-attachments/assets/43af6889-1f62-4cfc-a486-5b2a20b69b84" />

SecurityUpdate is a hidden folder

<img width="641" height="408" alt="Screenshot 2025-10-27 at 2 41 20 PM" src="https://github.com/user-attachments/assets/dcfc879c-b5f3-462d-a292-c16572d0da02" />

<img width="589" height="268" alt="image" src="https://github.com/user-attachments/assets/cd01e09f-0be1-4e3d-9b32-d4d23e8881fc" />


Event Viewer Registry Key Changes

<img width="864" height="731" alt="Screenshot 2025-10-28 at 11 15 44 AM" src="https://github.com/user-attachments/assets/d65d545d-4489-42d6-9192-ff711ac43820" />

<img width="870" height="747" alt="Screenshot 2025-10-28 at 11 16 12 AM" src="https://github.com/user-attachments/assets/f4e67a25-0205-4e63-953e-aab46b03c25b" />


To work on next:
- Event Viewer for Registry Key
- Report on sus files
