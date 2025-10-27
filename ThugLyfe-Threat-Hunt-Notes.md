## Pre Deployment:
<img width="557" height="217" alt="image" src="https://github.com/user-attachments/assets/ca4e9fd0-df15-4387-ac51-dc0840ad4674" />
<img width="952" height="307" alt="image" src="https://github.com/user-attachments/assets/fde774bd-08f3-46db-baf7-2950c5307dcd" />
<img width="962" height="531" alt="image" src="https://github.com/user-attachments/assets/8b7a9e86-6a15-44f1-8e71-045fa2bd4b74" />
<img width="609" height="696" alt="image" src="https://github.com/user-attachments/assets/a53c02e8-2920-4534-90d0-3df575dbd8e5" />
<img width="1011" height="285" alt="image" src="https://github.com/user-attachments/assets/fed9f210-3ddc-410e-8fc1-6745df62062e" />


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

To work on next:
- Display content in users folder
- fix icacls
- Further investigation on other stuff
