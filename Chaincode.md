_Tracking sequences on the supply chain_

## REST-Interface

We use the auto-generated REST interface of the hyperledger composer project. 
* For more information see: [composer-docs](https://hyperledger.github.io/composer/v0.16/integrating/getting-started-rest-api)
* For intalling the REST server with docker see: [docker-guide](https://hyperledger.github.io/composer/v0.16/integrating/deploying-the-rest-server.html)

### Installing 
To install the composer REST server tool, install with npm: 
```
npm install -g composer-rest-server
```
This tool generates your REST interface automatically. 

### Running

To bring your server up please type in the following comand and follow the instructions. 
```
composer-rest-server
```
Each time you bring up your server, a new interface is generated, using your [`.bna`-File](https://hyperledger.github.io/composer/v0.16/introduction/introduction)exa. 

### TODO: Example

## Transactions

_Disclaimer: The creation of assets, for example, cars, car-parts or reports is forbidden. If this step is necessary for your project, please adjust the [`permissions.acl`](https://github.com/Lebski/Supply-Blockchain/blob/master/permissions.acl) file._

### transaction `CreateCar`

Creates a new car and assigns a holder 

```JSON
{
  "$class": "sc.demonstrator.net.CreateCar",
  "productId": "Car001",
  "issuer": "resource:sc.demonstrator.net.Assembly_holder#5477"
}
```
### transaction `Assembly`

Mounts roof and shell to the given car object. 

```JSON
{
  "$class": "sc.demonstrator.net.Assembly",
  "car": "resource:sc.demonstrator.net.Car#2133",
  "roof": {
    "$class": "sc.demonstrator.net.Roof",
    "status": "ONSTOCK",
    "productId": "0151",
    "company": "resource:sc.demonstrator.net.Company#3509"
  },
  "shell": {
    "$class": "sc.demonstrator.net.Shell",
    "status": "ONSTOCK",
    "productId": "1381",
    "company": "resource:sc.demonstrator.net.Company#1307"
  }
}
```

### transaction `QACheck`

Writes results of a quality assurance check to the blockchain

```bash
{
  "$class": "sc.demonstrator.net.QACheck",
  "car": "resource:sc.demonstrator.net.Car#0893",
  "qaId": "inital_check",
  "lightCheck": true,
  "hornCheck": false
}
```

### transaction `ReadyForTransport`

Creates a new transport Report from given ID and attatches it to the car. 

```bash
{
  "$class": "sc.demonstrator.net.ReadyForTransport",
  "car": "resource:sc.demonstrator.net.Car#2559",
  "transId": "TransportReport01"
}
```

### transaction `TransportStart`

Initiates the transport.

```bash
{
  "$class": "sc.demonstrator.net.TransportStart",
  "car": "resource:sc.demonstrator.net.Car#1537"
}
```

### transaction `SensorStatusUpdate`

Updates sensor data. Sensor data should take values from 1-10. 
If sensor Data is negative or zero, nothing is changed. 

```bash
  "$class": "sc.demonstrator.net.SensorStatusUpdate",
  "car": "resource:sc.demonstrator.net.Car#5113",
  "tilted": 5,
  "acceleration": -1
```

### transaction `TransportStop`

Initiates end of transport.

```bash
{
  "$class": "sc.demonstrator.net.TransportStop",
  "car": "resource:sc.demonstrator.net.Car#4389"
}
```

### transaction `TakeOverFromTransport`

Holder takes ownership of car. 

```bash
{
  "$class": "sc.demonstrator.net.TakeOverFromTransport",
  "car": "resource:sc.demonstrator.net.Car#5729"
}
```

### transaction `Sold`

Car is sold to customer. 

```bash
{
  "$class": "sc.demonstrator.net.Sold",
  "car": "resource:sc.demonstrator.net.Car#0282"
}
```

### transaction `Setup`

Inital setup for testing. Creates one of a kind. 

```bash
{
  "$class": "sc.demonstrator.net.Setup"
}
```