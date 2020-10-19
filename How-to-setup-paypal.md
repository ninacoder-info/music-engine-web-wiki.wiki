First of all, please make sure you have a business account (for subscription and auto payment)

Follow this link to create your app

https://developer.paypal.com/developer/applications/

There is 2 type of app, make sure you choose LIVE (if you don't want to test with sandbox)

<img width="918" alt="Screen Shot 2020-10-19 at 17 41 51" src="https://user-images.githubusercontent.com/63708869/96440786-a6246580-1232-11eb-9aed-8b77860018a7.png">

<img width="889" alt="Screen Shot 2020-10-19 at 17 42 12" src="https://user-images.githubusercontent.com/63708869/96440795-a7ee2900-1232-11eb-8e6a-8a00b5ea15a1.png">

<img width="879" alt="Screen Shot 2020-10-19 at 17 43 25" src="https://user-images.githubusercontent.com/63708869/96440800-a9b7ec80-1232-11eb-800d-93a0de3c2538.png">

Copy your Client ID and Secret Key.

Open .env (the file located in the root of Music Engine Project). Find PAYPAL_APP_CLIENT_ID and PAYPAL_APP_SECRET then fill up your key.

    PAYPAL_APP_CLIENT_ID=ATukahwfoawChOh5GaSDnwWXVcfrZ0fIKmHsIJbC2onGh_fmIJIWy01EgrXqcfVSsawf
    PAYPAL_APP_SECRET=INWFNDJF32hbfWupKjCj-oiE4XVkUzKPSgHBNV61yoqMoHzHGrB9YqHM4wq9hbd6ZlLcI_iHWHDG

Don't forget login in to your admin, Settings -> Payments tab, turn off the paypal sandbox.

<img width="960" alt="Screen Shot 2020-10-19 at 17 46 36" src="https://user-images.githubusercontent.com/63708869/96441100-21861700-1233-11eb-826e-98f018901e67.png">

Done