_Bring up the sensors_

### Starting the script

Starting the script with no special authentification or anything else. 

```bash
cd Chain_rfid
python3 scan.py
```

### Authentication 

If you want to provide a specific authentication string, you can use the **parameter** `-a` and the authentication key. 

Please use integer values separated by spaces. 

```bash
python3 scan.py -a 255 255 255 255 255 255
```

### No authentication-mode

Some RFID-tags like the NTAG213 do NOT use authentication. If you are using one of these tags, use the **parameter** `-n` to avoid the authentication process, or the execution will fail. 

```bash
python3 scan.py -n
```

### Custom topic 

Of course, you can use a custom topic. 

Use `-t` to select any topic. 

Use `-c` to use a preselected topic. 

```bash
# use your own topic
python3 scan.py -t "this is my own topic"
# use predefined topic 
python3 scan.py -c "qm"
```
* default = "supply/sensor"
* shell = "manufacturer/arrival/shell"
* roof = "manufacturer/arrival/roof"
* create = "manufacturer/createCar"
* assembly = "manufacturer/assembly"
* qa = "manufacturer/qualityAssurance"
* ready = "manufacturer/readyForTransport"
* transport = "carrier/transport"
* temp = "carrier/transportation/temp"
* velocity = "carrier/transportation/velocity"
* dealer = "dealer/arrival"
* sale = "dealer/sale" 

### Custom Broker

Select your customs broker with `-b`. You can use URL as well as IPs. Use `-p` to specify the port you want to use. 

```bash
python3 scan.py -b "iot.eclipse.org" -p 1883
```
