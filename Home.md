Welcome to the Kurjun wiki!

# **Tempalte REST API**

To download artifact:

*Method*: GET  

*URL*: `http://your-host:8081/rest/kurjun/template/get?`

*Return*: Artifact with matching id

*Params*:

| Name          | Value                 |Description                    |
| ------------- |:---------------------:|-------------------------------|
| id            | fingerprint.md5       |fingerprint->owner fingerprint md5->file md5 checksum |


*Method*: GET  

*URL*: `http://your-host:8081/rest/kurjun/template/info?`

*Return*: Artifact metadata 

*Params*:

| Name          | Value                 |
| ------------- |:---------------------:|
| id            | fingerprint.md5       |
| name          | name                  |
| version | version |
|type|json/text|
|md5|md5-checksum|

*Method*: GET  

*URL*: `http://your-host:8081/rest/kurjun/template/list`

*Return*: Artifact metadata list


