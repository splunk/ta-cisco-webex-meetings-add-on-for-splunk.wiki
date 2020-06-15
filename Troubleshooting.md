Welcome to the ta-webex-meetings-add-on-for-splunk wiki!

## Test Connectivity to the WebEx API

Use below shell script ([`check_webex_api.sh`](https://gist.github.com/mayurah/fc6cd522e824cd04070c4ad1c1d9ff18)) to test connectivity with WebEx API.

- Save the content in **check_webex_api.sh** and run `chmod +x check_webex_api.sh`
- Usage Syntax: `./check_webex_api.sh sitename email_or_user password`

```bash
#!/bin/bash
# Usage: ./check_webex_api.sh sitename email_or_user password

if [ $# -eq 0 ]; then
    echo "No arguments provided"
    echo
    echo
    echo "Usage: ./check_webex_api.sh sitename email_or_user password"
    echo
    echo "Note: Ensure that the special characters in password are escaped."
    exit 1
fi

WEBEX_SITENAME=$1
WEBEX_USER_OR_EMAIL=$2
WEBEX_PASSWORD=$3

curl -v --location --request POST "https://$WEBEX_SITENAME.webex.com/WBXService/XMLService" \
--header 'Content-Type: application/xml' \
--data "<?xml version='1.0' encoding='UTF-8'?>
<serv:message xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'>
    <header>
        <securityContext>
            <webExID>$WEBEX_USER_OR_EMAIL</webExID>
            <password>$WEBEX_PASSWORD</password>
            <siteName>$WEBEX_SITENAME</siteName>
        </securityContext>
    </header>
    <body>
        <bodyContent xsi:type=
            'java:com.webex.service.binding.history.LstmeetingusageHistory'>
            <listControl>
                <serv:startFrom>1</serv:startFrom>
                <serv:maximumNum>10</serv:maximumNum>
                <serv:listMethod>AND</serv:listMethod>
            </listControl>
            <order>
                <orderBy>STARTTIME</orderBy>
                <orderAD>DESC</orderAD>
            </order>
        </bodyContent>
    </body>
</serv:message>"
```

**Note:**
- `<site>` is your WebEx sitename. (i.e. site would be splunk for splunk.webex.com)
- `<user>` is your WebEx localuser or email.
- `<pass>` with your WebEx user's password. (**Note**: ensure you escape any special character in the password in bash)

## Postman Collection for WebEx XML API used in TA

- Link to Postman collection JSON (Gist)
https://www.getpostman.com/collections/77b7966231dab954d842
- Steps to import Postman collection:
1. Access the `Postman` application.
2. Click on `import` button on the top left corner.
3. Click on `Link` button in the pop up window. 
4. Copy & Paste the above link into the text box.
5. Click on `Continue`.
6. Click on `Import`.
7. Select the request that you want to send, and replace the placeholders with the true values. 

**Note:**<br>
Go to the request `body` part to replace the placeholders.
- `<webExID>` is your WebEx localuser or email.
- `<password>` is your WebEx user's password. 
- `<siteName>` is your WebEx sitename. (i.e. site would be splunk for splunk.webex.com) 
- `{{Site}}` (**in URL part**) is your WebEx sitename. (i.e. site would be splunk for splunk.webex.com) 



## Check Splunk Logs

- SPL description: `index=_internal sourcetype="taciscowebexmeetingsaddonforsplunk:log"`
- SPL description: `index=_internal *error*`

**Note:**
- `Log level`: Make sure the log level is set to `DEBUG`. Configuration steps:
1. Access the TA from the list of applications.
2. Click on `Configuration` button on the top left corner.
3. Click on `Logging` button.
4. Select `DEBUG`.
- `Time picker`: Set the Time picker to `Last 15 minutes`.



## Create a Service Account

Create the service account in Webex Meetings site admin portal (CompanyXYZ.webex.com).  Attached is the sample Screenshots.  Once the API user was created it was linked to the Control Hub because we have linked sites.
 
Based on which Webex you have, the account creation might be different.  
 
If you have to go to admin.webex.com (Control Hub) to login and manage your webex account, you may run into some issues.  Generally, Webex Teams and Webex Meetings portal are completely automated from Active directory connector and adding a **local user** is **DISABLED** as soon as AD connector is set up.  

If you do not have any automation enabled, you should be able to create a user, you will have to assign a license to the user and then give the user partial **Site Admin** read-only rights.   
  
If you are managing the site from **Control Hub**, please take a look at this link it should help. 

Alternatively, [Add-Users-Manually-in-Cisco-Webex-Control-Hub ](https://help.webex.com/en-us/v71ztb/Add-Users-Manually-in-Cisco-Webex-Control-Hub ) can also be a workaround if you have AD Connector setup as well.
