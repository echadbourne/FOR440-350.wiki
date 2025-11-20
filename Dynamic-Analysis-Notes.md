Install and setup Podman

`sudo apt install podman`

At the end of the file /etc/containers/registries.conf add:
- `unqualified-search-registries = ["docker.io"]`

Install pip - `sudo apt install python3-pip`
- `pip install podman-compose` - Don't run with sudo

- `podman cp [ID of container]:[file location] [destination file location]`
- `podman ps` - list podman containers

https://docs.podman.io/en/latest/markdown/podman-cp.1.html

https://podman.io/docs

<img width="1110" height="310" alt="image" src="https://github.com/user-attachments/assets/53d62e68-6e3b-4b29-bcb2-df76f0a5b691" />
