# Sample of API Specificaton sheet
## for web Manager 
## version 1.0.0
## Prepared by   
Masahiko Watanabe  
ESPEC CORP. Network Business project    
Nov. 7 2017  
## reviewed by  
Taro Tabai  
ESPEC CORP. Network Business project  
Nov. 7 2017  
 
## approval  
Hanako Tabai  
ESPEC CORP. Network Business project  
Nov. 7 2017  
## approval   
John Smith  
ESPEC NORTH AMERICA  
Nov. 7 2017  

## approval  
Siu Ming  
Espec China  
Nov. 7th 2017  

----
* **APIs for web Manager and web Controller which used by onlineCore**
* **Contents**
   - [temperature](#temp)
   - [humidity](#humi)
   - [mode](#mode)
   - [chamber name](#cname) 
   - [chamber datetime](#cdate)
   - [(pressure)](#press)
   - [graph data](#gcsv) 

----
1. <a name="temp">**Temperature**
* **Function**
monitor temperature PV, SV, High Limit, Lo Limit  
* **URL**  
/app/app.app  
* ** Method**  
GET  
* **URL parameters**  
   * required  
temp=[]  
   * optional  
none  
* **Success Response**  
   * code  
none  
   * **content**  
```
{"temp":
    {"limit_high": high limit temperature,
     "limit_low": low limit temperature,
     "monitored": temperature PV,
     "target": temperature SV,
    }
 }
````
* **Error Response**  
   * code  
none
   * content  
{item: {"error": error information}}
* **sample**  
    * request  
http://172.20.192.99/app/app.app?temp=[]
    * response  
```
{ "temp": {
"limit_high": 150.0,
"limit_low": -70.0,
 "monitored": 53.9,
 "target": 100.0
 }
}
```
----
2. <a name="humi">**humidity**

* **Function**
monitor humidity PV, SV, High Limit, Lo Limit  
* **URL**  
/app/app.app  
* ** Method**  
GET  
* **URL parameters**  
   * required  
humi=[]  
   * optional  
none  
* **Success Response**  
   * code  
none  
   * **content**  
```
{"humi":
    {"limit_high": high limit humidity,
     "limit_low": low limit humidity,
     "monitored": humidity PV,
     "target": humidity SV,
    }
 }
````
* **Error Response**  
   * code  
none
   * content  
{item: {"error": error information}}
* **sample**  
    * request  
http://172.20.192.99/app/app.app?humi=[]
    * response  
```
{ "humi": {
"limit_high": 150.0,
"limit_low": -70.0,
 "monitored": 53.9,
 "target": 100.0
 }
}
```

3. <a name="mode">**mode**

4. <a name="cname">**chamber name**

5. <a name="cdate">**chamber datetime**

6. <a name="gcsv">**graph data**





 
