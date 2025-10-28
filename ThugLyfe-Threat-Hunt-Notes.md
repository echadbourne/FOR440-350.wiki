## Pre Deployment:
<img width="557" height="217" alt="image" src="https://github.com/user-attachments/assets/ca4e9fd0-df15-4387-ac51-dc0840ad4674" />
<img width="952" height="307" alt="image" src="https://github.com/user-attachments/assets/fde774bd-08f3-46db-baf7-2950c5307dcd" />
<img width="962" height="531" alt="image" src="https://github.com/user-attachments/assets/8b7a9e86-6a15-44f1-8e71-045fa2bd4b74" />
<img width="609" height="696" alt="image" src="https://github.com/user-attachments/assets/a53c02e8-2920-4534-90d0-3df575dbd8e5" />
<img width="1011" height="285" alt="image" src="https://github.com/user-attachments/assets/fed9f210-3ddc-410e-8fc1-6745df62062e" />
<img width="1218" height="871" alt="image" src="https://github.com/user-attachments/assets/695e9dec-04f0-43ad-a4de-59906dcbc3f0" />
<img width="1194" height="444" alt="image" src="https://github.com/user-attachments/assets/480a026f-91fb-4adb-ba84-4d068b190109" />
<img width="1203" height="862" alt="image" src="https://github.com/user-attachments/assets/55f45381-0c8c-4a43-85a4-c228cba094b8" />
<img width="1204" height="867" alt="image" src="https://github.com/user-attachments/assets/d287a311-1b67-4516-9ded-3b9d47501577" />
<img width="1209" height="865" alt="image" src="https://github.com/user-attachments/assets/049e9b10-7714-40e7-b757-0c0470e62bc3" />
<img width="1190" height="861" alt="image" src="https://github.com/user-attachments/assets/3373158d-228f-4d15-a96e-a68a89cc3e7b" />
<img width="1225" height="284" alt="image" src="https://github.com/user-attachments/assets/0b4068a8-27ef-4254-8bee-8714d7e522e5" />
<img width="1219" height="830" alt="image" src="https://github.com/user-attachments/assets/92ebea5c-d9ae-48c3-afd6-1ad95a44a467" />
<img width="1214" height="865" alt="image" src="https://github.com/user-attachments/assets/c1746fdc-96e4-42bc-b175-1a1074980e90" />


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
