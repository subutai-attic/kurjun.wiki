# **Kurjun Installation**


**First run:**

Clone the project from Kurjun Git repo

Navigate to root folder of the project

Execute `mvn clean install`

**WAR FILE(kurjun.war)** will be located under kurjun/kurjun-web/target/kurjun.war

War file can be deploy to Jetty


**Setting System Owner**

Kurjun at first setup needs the Owner to be set (SuperUser). Kurjun-Owner will be set only once.

1. Register User. 

 POST: url/rest/identity/user/add
 Params: key = PUBLIC-KEY

2. Set Owner

 POST: url/rest/relations/owner/set
 Params: fingerprint = FINGERPRINT-OF-THE-OWNER

