Reference: https://kravensecurity.com/threat-hunting-with-velociraptor-environment-setup/

Start by downloading the latest debian linux package from https://docs.velociraptor.app/downloads/

Start the installation wizard with: 
```
./velociraptor-v0.75.2-linux-amd64 config generate -i
```
- I set the admin user to my firstname.lastname and my default password

Now create an installation package with the server.config.yaml
```
./velociraptor-v0.75.2-linux-amd64 --config server.config.yaml debian server --binary [full path of downloaded binary]
```