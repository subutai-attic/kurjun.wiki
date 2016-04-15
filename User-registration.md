## Registration
1) Kurjun authorisation uses gpg key pairs, so first, you should have keys in your system. Generate it if you don't have one

`gpg --gen-key`

2) Export gpg public key

`gpg --armor --export <user>`

3) Go here and "Add user" with public key from previous step:

[https://eu0.cdn.subut.ai:8338/kurjun/login](https://eu0.cdn.subut.ai:8338/kurjun/login)

4) Take "auth id" from Kurjun response and write it to file

5) Generate <auth id file>.asc by signing file with auth id using following command:

`gpg --armor -u <user> --clearsign <auth id file>`

6) Copy your fingerprint from https://eu0.cdn.subut.ai:8338/kurjun/users and go to login page:

[https://eu0.cdn.subut.ai:8338/kurjun/login](https://eu0.cdn.subut.ai:8338/kurjun/login)

7) Paste your fingerprint into "fingerprint" line and text from <auth id file>.asc to "Message" field, press "Login"

### After that you will be able to upload your files.

**NOTE:**

1. Please use proper repositories for your files - deb packages to "apt repo", subutai templates to "Template repo", anything else - "raw file"

2. After upload, please remove "eu0." part from link to file

3. You cannot remove files that were uploaded by another user

4. Before uploading new file, it's better to remove previous version of this file

5. If you don't see new file after upload or you receiving old version instead of new one, most probable reason here is cache. If it is urgent - ask sysnet to flush the CDN cache