## Authorization
### Facebook Socialite Authentication
- Firstly, we create our Facebook app so that we can get a ‘client_id’ and ‘client_secret’ from Facebook.
![Screenshot](Documentation/assets/images/Screen Shot 2020-08-20 at 10.45.09.png)
- We do this by going to Facebook’s developers URL: https://developers.facebook.com/ and log in with your Facebook account.
  Go to ‘My Apps’, proceed to ‘Add New App’ as shown below…
![Screenshot](Documentation/assets/images/Screen Shot 2020-08-20 at 10.45.32.png)
- Next, input your App name and click on ‘Create App Id’ as shown below…
![Screenshot](Documentation/assets/images/Screen Shot 2020-08-20 at 10.45.58.png)
- Next, go to Settings -> Basic, copy your app_id and app_secret.
![Screenshot](Documentation/assets/images/Screen Shot 2020-08-20 at 10.46.38.png)
- Remember to click on show to view and copy your app_secret. This is illustrated below…
![Screenshot](Documentation/assets/images/Screen Shot 2020-08-20 at 10.54.25.png)
- Next, click on the ‘+’ button beside ‘PRODUCTS’, select ‘Facebook Login’, also select ‘www’. Then add your website URL: https://yoursite.com and click on ‘Save’ as shown below…
- We’re done with all App settings, now let’s go over to STEP 4.
  STEP 4: Now got to your ‘.env’ file and update with these:
```
FACEBOOK_APP_ID=xxxxxxxxxxxxxxxx
FACEBOOK_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxx
FACEBOOK_APP_CALLBACK_URL=https://musicengine.top/connect/facebook/callback
```
- Remember to replace APP_ID and APP_SECRET with those received from facebook.
