`net accounts` 

Suspicious Accounts:
- Administators
- SYSTEM_SERVICE

`Get-ScheduledTask`

Investigate Scheduled Tasks with no task path 

<img width="963" height="374" alt="Screenshot 2025-10-26 at 1 36 47 PM" src="https://github.com/user-attachments/assets/0bb94738-1dae-41e3-8d6a-bf01806774f9" />

The task was created not too long ago

<img width="695" height="366" alt="Screenshot 2025-10-27 at 2 35 04 PM" src="https://github.com/user-attachments/assets/edf9a734-3612-4613-b703-21bd49b110d5" />


`Get-ChildItem -Path c:\users\public -file -recurse`

Investigate suspicious files

<img width="650" height="266" alt="Screenshot 2025-10-26 at 1 48 25 PM" src="https://github.com/user-attachments/assets/4703b2d5-1f0e-4627-acce-0ff1bcee2c6a" />

To work on next:
- Display content in users folder
- fix icacls
- Further investigation on other stuff
