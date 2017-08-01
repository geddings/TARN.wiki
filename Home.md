# Welcome to the TARN wiki!

## REST APIs for interacting with TARN

### General
Getting general info about the TARN service:   
`curl http://<controller-ip>:<rest-port>/wm/tarn/info/json`
________
### Autonomous Systems
Getting every configured Autonomous System:  
`curl http://<controller-ip>:<rest-port>/wm/tarn/as/json`
________
Configuring a new Autonomous System:  
`curl -X PUT http://<controller-ip>:<rest-port>/wm/tarn/as/json -d '<json>'` <--*Notice the tick marks around \<json\>*  
With _\<json\>_ being:  
```json
{
    "as-number"       : "1",
    "internal-prefix" : "10.0.0.0/16"
}
```
________
Getting a specific Autonomous System:  
`curl http://<controller-ip>:<rest-port>/wm/tarn/as/<as-number>/json`  
________
Adding|Removing a prefix to|from an Autonomous System:  
`curl -X PUT|DELETE http://<controller-ip>:<rest-port>/wm/tarn/as/<as-number>/json -d '<json>'`  
With _\<json\>_ being:  
```json
{
    "prefix" : "40.0.0.0/16"
}
```
________