Reference: https://kravensecurity.com/threat-hunting-with-velociraptor-environment-setup/

## Server Installation

Start by downloading the latest debian linux package from https://docs.velociraptor.app/downloads/

Start the installation wizard with: 
```
./velociraptor-v0.75.2-linux-amd64 config generate -i
```
- I set the admin user to my firstname.lastname and my default password
- When it asks you to set a domain name do not do this, and leave it at localhost. If you do set it, you will need to change the config files later to have the ip address of the server rather than the name you set

Now create an installation package with the server.config.yaml
```
./velociraptor-v0.75.2-linux-amd64 --config server.config.yaml debian server --binary [full path of downloaded binary]
sudo dpkg -i velociraptor-server-0.75.2.amd64.deb
```

> I ran to an issue where the "dpkg frontend lock was locked by another process with pid 9422," I had to run ` sudo dpkg-reconfigure -plow unattended-upgrades` and turn it off to kill the process. Alternatively, you can run `sudo kill 9422'

Restart and check the status of the service with:
```
systemctl restart velociraptor_server.service
systemctl status velociraptor_server.service
```

Open the web interface by going to https://127.0.0.1:8889 and sign in with the username and password you set

## Client Installation

On the server, go to the server artifacts tab, create a new collection (+) and search for Server.Utils.CreateMSI

<img width="1142" height="657" alt="image" src="https://github.com/user-attachments/assets/a8e5e8e4-c642-4df0-853a-36178eae971a" />

Select it, then select launch

Then click on the new entry and go to the "Uploaded Files" tab. Under vfs_path there is a file you can download. Download it, and get it to the client. Once there, run it on the client.

<img width="1137" height="417" alt="image" src="https://github.com/user-attachments/assets/59b4b3ec-024f-4c65-a594-32823ff1c5d3" />

After the msi runs, velociraptor should be in the "services" of the client. Then, if you go back to the ubuntu server, it should show up in the client list when you click the search button

<img width="1198" height="342" alt="image" src="https://github.com/user-attachments/assets/e072ed3f-e912-4fd8-ac1e-0d3bcbe097af" />



