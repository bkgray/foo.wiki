## Creating the client\_secrets.json and oauth2service.json files for GAM
To use GAM, you need to create your own client\_secrets.json and oauth2service.json files. These give you your own personal quota of API requests.

See these [YouTube videos](https://goo.gl/slo06E) for a demonstration of the process of creating the credentials and authorizing the required API scopes.

## Steps

1. Log into Google Apps
1. Create a Google API Project 
    1. point your web browser to [console.developers.google.com](http://console.developers.google.com)
    1. click on `Select a project` and choose `Create a project` <img src="https://cloud.githubusercontent.com/assets/1683475/11021172/d8027044-85fe-11e5-9ad4-c048ac1c85ad.png" align="center" width="400"  Vspace="5" >
    1. enter a project name.  Make the name distinctive and easily identifiable as a GAM project.  The name must be between 4 and 30 characters <img src="https://cloud.githubusercontent.com/assets/1683475/11021175/d806bf78-85fe-11e5-86ba-fca9e7c375fe.png" align="center" width="400"  Vspace="5" >
    1. check the box to agree to the terms and then click the `Create` button
    1. within a few second, your project will be created and the web page will switch to that project
1. Authorize specific APIs to work with GAM
    1. in the left side menu, click on `API & Auth`, and then click on `APIs` <img src="https://cloud.githubusercontent.com/assets/1683475/11021173/d805ec74-85fe-11e5-8688-3b75cba9b200.png" align="center" width="400"  Vspace="5" >
    1. near the top of the next window, click on `Enabled APIs` <img src="https://cloud.githubusercontent.com/assets/1683475/11021174/d80604d4-85fe-11e5-9e0f-96163e612282.png" align="center" width="400"  Vspace="5" >
    1. some APIs are enabled for all projects by default.  GAM does not use any of them, so disable them
        1. at the far right of each listed API, click the `Disable` button <img src="https://cloud.githubusercontent.com/assets/1683475/11021176/d8098adc-85fe-11e5-88b9-978c7ada7ad5.png" align="center" width="400"  Vspace="5" >
        1. in the pop-up dialog, click `Disable` to confirm <img src="https://cloud.githubusercontent.com/assets/1683475/11021177/d80e77ae-85fe-11e5-8452-ee7eb00b7b0a.png" align="center" width="400"  Vspace="5" >
        1. wait for the API to be disabled
        1. repeat for all listed APIs
    1. near the top of the page, click on `Google APIs` <img src="https://cloud.githubusercontent.com/assets/1683475/11021178/d8131796-85fe-11e5-8fd8-1bd1024ea1f8.png" align="center" width="400"  Vspace="5" >
    1. enable the APIs listed below
        1. in the search box, start typing the the first few letters of the name of an API, then click on that API
        1. in the next screen, click on `Enable API` <img src="https://cloud.githubusercontent.com/assets/1683475/11021153/d7c38b5e-85fe-11e5-88bb-29125868d43b.png" align="center" width="300"  Vspace="5" >
        1. when the screen confirms that the API is enabled, click the arrow to return to the list of all Google APIs
        1. repeat for each API listed below 
    1. near the top of the window, click on `Enabled APIs` again and verify that you have enabled all of the required APIs <img src="https://cloud.githubusercontent.com/assets/1683475/11021154/d7d3b808-85fe-11e5-9df0-27af268ebaf4.png" align="right" width="200"  Vspace="5" >
        Required APIs:
        * Admin SDK
        * Apps Activity API
        * Calendar API
        * Drive API
        * Enterprise License Manager API
        * Gmail API
        * Google Classroom API (Google for Education domains only)
        * Groups Settings API
1. Create the Credentials files
    1. create client_secrets.json
        1. in the left side menu under `APIs and auth`, click on `Credentials`
        1. near the top of the screen, click on `Oauth consent screen` <img src="https://cloud.githubusercontent.com/assets/1683475/11021159/d7de9b10-85fe-11e5-8f08-8ece5e4b005a.png" align="center" width="400"  Vspace="5" >
        1. enter a _Product name_.  It can be the same project name that you used previously
<img src="https://cloud.githubusercontent.com/assets/1683475/11021155/d7da7dd2-85fe-11e5-96be-9805a9054e1b.png" align="center" width="400"  Vspace="5" >
        1. at the bottom of the screen, click `Save` 
        1. in the center of the Credentials screen, click on `Add credentials` and choose `OAuth 2.0 client ID` <img src="https://cloud.githubusercontent.com/assets/1683475/11021156/d7daeef2-85fe-11e5-971d-f961f349caaa.png" align="center" width="400"  Vspace="5" >
        1. on the next screen, choose `Application type Other`, enter a name, and click `Create`.  You can use the same name as the project.  
        1. Click the `Save` button.
        1. in the pop-up confirmation window, click `OK`.  You do not need to record the client ID or client secret
        1. on the next screen, click the name of the project <img src="https://cloud.githubusercontent.com/assets/1683475/11021157/d7dc5c74-85fe-11e5-94c3-f151a00cf80a.png" align="center" width="200"  Vspace="5" >
        1. on the next screen, near the top of the page click on `Download JSON`
        1. save the file to the same folder as GAM.exe or GAM.py and rename the file to *`client_secrets.json`*
        1. at the top of the screen, click the arrow button to return to the `Credentials` screen
    1. create oauth2service.json
        1. click `Add credentials` and select `Service account` <img src="https://cloud.githubusercontent.com/assets/1683475/11021163/d7eb2024-85fe-11e5-9078-a5d5ff01e3e2.png" align="center" width="400"  Vspace="5" >
        1. select the `JSON` key type and click `Create` <img src="https://cloud.githubusercontent.com/assets/1683475/11021162/d7e9add4-85fe-11e5-9991-ab6605bca52d.png" align="center" width="300"  Vspace="5" >
        1. a file download will start automatically.  Save the file to the same folder as GAM.exe or GAM.py and rename the file to *`oauth2service.json`* <img src="https://cloud.githubusercontent.com/assets/1683475/11021161/d7e8f5f6-85fe-11e5-9545-55a3ab52be21.png" align="center" width="200"  Vspace="5" >
        1. in the pop-up dialog, click `Close`
1. Run GAM to authorize the configuration
    1. open a command line window and navigate to the folder that contains gam.exe or gam.py
    1. run the command `gam info domain`
    1. the configuration options will be displayed.  All API scopes will be selected by default. Choose the last option in the list (`Continue`): type its option number and press `Enter`. <img src="https://cloud.githubusercontent.com/assets/1683475/11021164/d7eb5ce2-85fe-11e5-8e59-845f1fa7869e.png" align="center" width="400"  Vspace="5" >
    1. a browser window will open to display the confirmation screen.  
        1. if the computer that you are running GAM on does not have a web browser, you can use a browser on another computer to complete this step.  On the other computer, enter the goo.gl short URL that is displayed in the command line window <img src="https://cloud.githubusercontent.com/assets/1683475/11021166/d7f32594-85fe-11e5-84f3-5b0f21cf3e98.png" align="center" width="300"  Vspace="5" >
    1. scroll to the bottom of the list of permissions and click `Allow` <img src="https://cloud.githubusercontent.com/assets/1683475/11021165/d7ef8088-85fe-11e5-9539-655ef58d3852.png" align="center" width="400"  Vspace="5" >
    1. the web page will report that the authentication flow has completed.
    1. in the command line window, the GAM command will complete, and you will see information about the Google Apps domain
1. Authorize the API scopes for use with GAM in the Admin Console
    1. in the Developer’s console [console.developers.google.com](http://console.developers.google.com), in the left side menu click on `APIs and auth`, and then click on `Credentials`
    1. select to the project you just created
    1. select the `Client ID` and copy it (Control/Command-C).  The Client ID is a long string that ends in `.googleusercontent.com` <img src="https://cloud.githubusercontent.com/assets/1683475/11021168/d7f824cc-85fe-11e5-98fa-5d6b660cc064.png" align="center" width="700"  Vspace="5" >
    1. log into Google Apps using a domain super-admin account
    1. go to the [Gogle Apps Admin Console](http://admin.google.com)
    1. click the `Security` icon <img src="https://cloud.githubusercontent.com/assets/1683475/11021167/d7f83318-85fe-11e5-8e82-554c35742f43.png" align="center" width="200"  Vspace="5" >
    1. in the Security console, click on `Show more`, then `Advanced settings`, then `Manage API client access`
    1. near the top of the screen, paste the Client ID into the field labeled `Client Name`
    1. select the entire list of API scopes below, copy it (Control/Command-C) and paste it into the field labeled `One or More API Scopes` on the Admin Console screen
    1. click the `Authorize` button <img src="https://cloud.githubusercontent.com/assets/1683475/11021170/d7fa4e50-85fe-11e5-83f8-bfb587c7d2fb.png" align="center" width="900" Vspace="10" >
    1. in the list of projects and scopes, the Client ID will appear in the left column and the list of API scopes will appear in the right column <img src="https://cloud.githubusercontent.com/assets/1683475/11021171/d7ff224a-85fe-11e5-9ee4-187e757de92c.png" align="center" width="400"  Vspace="5" >
        * API scopes to authorize:

> ````
https://www.googleapis.com/auth/calendar, 
https://mail.google.com/, 
https://www.googleapis.com/auth/activity, 
https://www.googleapis.com/auth/drive, 
https://www.googleapis.com/auth/plus.login, 
https://www.googleapis.com/auth/plus.me, 
https://www.googleapis.com/auth/siteverification, 
https://www.googleapis.com/auth/cloudprint, 
https://www.googleapis.com/auth/classroom.rosters, 
https://www.googleapis.com/auth/classroom.courses, 
https://www.googleapis.com/auth/classroom.profile.emails, 
https://www.googleapis.com/auth/classroom.profile.photos, 
https://www.googleapis.com/auth/admin.datatransfer, 
https://www.googleapis.com/auth/admin.directory.customer, 
https://www.googleapis.com/auth/admin.directory.domain
````

GAM is now ready for use.

From time to time, Google changes one or more of the tools used in this process.  Some of the steps may change, or what you see on the screen may differ from what is shown here.  Please post a comment in the discussion forum if you find an outdated or incorrect instruction (or just fix it - anyone can edit the wiki).