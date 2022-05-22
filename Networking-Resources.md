1. measure a raspberry pi’s temp with `measure_temp.py`:

```python

import os
import time

def measure_temp():
        temp = os.popen("vcgencmd measure_temp").readline()
        return (temp.replace("temp=",""))

while True:
        print(measure_temp())
        time.sleep(1)
```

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
sudo nano /usr/bin/script.sh
```

```
#!/bin/bash

while true
do
 // Your statements goes here
 sleep 10
done
```
