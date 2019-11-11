Scholarsphere 4 is an oauth client for our "proxy" application. To run locally and test an authenticated user, one can run the authproxy locally. 

the authproxy is located at https://github.com/psu-stewardship/psu-authproxy


Start up psu-authproxy as per it's README. to configure an client-id and secret for scholarsphere, configure the following values

visit http://localhost:3001/oauth/applications

* Name: ss-local
* Redirect URI: http://localhost:3000/users/auth/psu/callback
* Confidential: checked
* Scopes: public

Once the Oauth Client Application is configured, set the following in your env , or application.yml
```
OAUTH_APP_ID: 
OAUTH_APP_URL: # this is likely http://localhost:3001
OAUTH_APP_SECRET:
```
