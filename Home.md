

# Implementation

## 1. GetTokenAPI (POST)

    

>  **https://archiver1.intellicar.in/apiplatform/getlaftoken**

> **Param**

```
{
	"device_id":"3B0D2AE9F56B7A34",
	"starttime":164458163800,
	"endtime": 1676117638000,
	"modules":[ 1, 2, 3, 4, 5 ,6,12],
	"phone_publickey":"DB6745BB159E85EEC52D356C36035D1E0968928391AAACFFC72C092E47C05549"
}
```
  
  

> **Response**

  
```
{
	"status": "SUCCESS",
	"data": {
		"device_id": "3B0D2AE9F56B7A34",
		"device_name": "3B0D2AE9F56B7A34",
		"token": "01586E784A26000000707B6540860100000093DEF3EC7E010000070100020003000400050006000C0024ECC9DFA26DB136498D204E80F604AA3352E019D37F937050F0722824795C3ADB6745BB159E85EEC52D356C36035D1E0968928391AAACFFC72C092E47C0554938DE2E2F3714897C1A5C420478E5C606AF4169058870B9CE82EE294C99B27FFCFF1A6FB6FE48830130AC1DCB48C4C4F5292BF0284BAA584C23245A0281433D06"
	},
	"err": null,
	"msg": "Got the token"
}
```
**Modules**
Modules code      | Module Name | 
---               | ---         | 
GPS               | 1           |
GSM               | 2           |
Accelerometer     | 3           |
DeviceIO          | 5           |
Device Info       | 6           |
CAN               | 12          |

### phonePrivateKey & phone_publickey

```
import CryptoKit

let  phonePrivatKey = Curve25519.KeyAgreement.PrivateKey()
lazy  var  phonePublicKey = phonePrivatKey.publicKey

func phonePublicKeyHexString(phonePublicKey:Curve25519.KeyAgreement.PublicKey) -> String{
	return phonePublicKey.rawRepresentation.bytes.bytesToHex(spacing: "")
}
```

### Extension
```
extension  Data {
	var  bytes: [UInt8] {
		return [UInt8](self)
		}
}

extension  Array  where Element == UInt8 {

	public  func  bytesToHex(spacing: String) -> String {
		var hexString: String = ""
		var count = self.count
		for byte in  self{
			hexString.append(String(format:"%02X", byte))
			count = count - 1
			if count > 0{
				hexString.append(spacing)
			}
		}
		return hexString
	}
	
}
```



## 2. SDK Initialization
    
> **Note**:-  Add NSBluetoothAlwaysUsageDescription to info.plist

```
import LAFM

LAFMDevice.shared.setToken(Token: JSON, phonePrivatKey: Curve25519.KeyAgreement.PrivateKey)
```

-   The token is obtained from gettoken API
-   The parameter passed is in JSON format
-   phonePrivatKey is Curve25519 Private key (Mensioned above)
-  Passing the full JSON you receive from gettoken API's data object

> **Example**  token

```
{
	"device_id": 1003,
	"device_name": "3B0D2AE9F56B7A34",
	"token": "0240420F0000000000000000008FD0D3D97E01000001C0763AD97E01000007010002000300040005000600070024ECC9DFA26DB136498D204E80F604AA3352E019D37F937050F0722824795C3ADB6745BB159E85EEC52D356C36035D1E0968928391AAACFFC72C092E47C0554972F31EFAE0E34DA51D87B9F1C8EBD35F7B78A02E42AC14EE6F973B721ADF0E4E4581E5252599E493D8BECE06BE658A071C995FC3A26ADCB931BFDE735ED9420D",
	"debug": false
}
```

## 3. Callback Handler

```
LAFMDevice.shared.callbackHandler = { json in
	print(json)	
}
```
-   Any operation performed or any updates from the device will be received from this callback
-   Data received will be in JSON format

**Types of Message**
Type of messages           | Description                                                | 
---                        | ---                                                        |  
gps                        | GPS information                                            |
gsm                        | GSM information                                            |
can                        | CAN information                                            |
acc                        | accelerometer information                                  |
device_io                  | Device I/O Information                                     |
device_info                | Device Informations                                        |
timestamp                  | Create connection between mobile app and device (Optional -  no needed to call, when an action is 
**Status**                 |                                                            |
connection_status          | Current Bluetooth connection status                        |
phone_bluetooth_status     |Mobile Bluetooth state code ( Default CoreBluetooth states) |


> **Example** callback response format for connection_status

```
{
"msgtype" : "connection_status",
"data" : {
	"status" : "scanning",
	"err" : null
	}
}
```
**Connection Status**

Connection Status               | Description                                                | 
---                             | ---                                                        |  
scanning                        | Scanning for device                                        |
scanningStoped                  | Scanning stoped                                            |
found                           | Device found when scanning                                 |
notFound                        |Device not found after scanning                             |
connecting                      | Starting connection process for the device found           |
failledToConnect                | Unable to establish a connection with device               | 
connected                       | Connection with device successfully                        |
disConnected                    | Connection closed                                          |
authorized                      | Valid connection to device (Valid token)                   |
unAuthorized                    | InValide connection to device (InValid token)              |

> **Example** callback response format for phone_bluetooth_status

Here default CoreBluetooth status is used (refer CBManagerState in CBManager for iOS)
```
{
"msgtype" : "phone_bluetooth_status",
"data" : {
	"state" : 4
	}
}
```


<img width="648" alt="Screenshot 2022-02-17 at 4 25 30 PM" src="https://user-images.githubusercontent.com/7425577/154464291-e4d9f407-4e54-401c-86c9-8df976945d3c.png">

<img width="655" alt="Screenshot 2022-02-21 at 3 40 16 PM" src="https://user-images.githubusercontent.com/7425577/154934361-bf631d45-095e-44e3-ba04-ea2c5b9ee381.png">

## 3. Sending Commands
```
let json = LAFM.JSON([ "action":<ACTION>])
LAFMDevice.shared.exec(command: json)
```

> **Example** parameter format
```
{
	"action": "get_can", // operation name
	"data":null // extra data to if passed if needed (optional)
}
```


Actions           | Description                     | 
---               | ---                             | 
get_gps           | To get GPS data                 |
get_gsm           | To get GSM data                 |
get_can           | To get CAN data                 |
get_acc           | To get accelerometer data       |
get_device_io     | To get device I/O               |
get_device_info   | To get device details           |
connect           | Create connection between mobile app and device (Optional -  no needed to call, when an action is performed connection check is automatically done)             |
disconnect        | To end an existing connection   |


