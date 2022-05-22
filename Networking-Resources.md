1. measure a raspberry pi’s temp with [`measure_temps.py`](https://github.com/selmling/Analytics-and-Data-Exploration/blob/master/python_scripts/measure_temps.py)

2. Mount an smb share within terminal:

```bash
sudo mount -t cifs -o username=pi //192.168.0.XXX/Downloads /mnt/WD_disk/
```

3. Transfer a file:

```bash
rsync -ah --progress [file] [directory]
```

4. Open up permissions on directory

```bash
sudo chmod -R 777 /srv/dev-disk-by-uuid-40fcf7a3-a413-452d-8751-318146c099ce/Video_Share/
```

5. create a bash script:

```bash
sudo nano /usr/bin/maintenance.sh
```

```bash
#!/bin/bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
sudo apt autoclean
```
