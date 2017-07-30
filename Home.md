# Welcome to the TARN wiki!

## REST APIs for interacting with TARN

### General
Getting general info about the TARN service:  
`curl http://<controller-ip>:<rest-port>/wm/tarn/info/json`

### Autonomous Systems
Getting every configured Autonomous System:  
`curl http://<controller-ip>:<rest-port>/wm/tarn/as/json`

Configuring a new Autonomous System:  
`curl -X PUT http://<controller-ip>:<rest-port>/wm/tarn/as/json -d '<as-json>'` <--*Notice the tick marks around \<as-json\>*  
With _\<as-json\>_ being:  
```json
{
    "as-number"       : "1",
    "internal-prefix" : "10.0.0.0/16"
}
```