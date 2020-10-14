How to upgrade from version 1.0.7 to 1.0.8

This update is very complex, but good news is you will only need to follow the instruction for this update. All other ongoing update will be done automatically by admin panel.

Delete all files from your server, except .env and Storage folder.

Upload all the files which you just downloaded from codecanyon.

`Go to storage/framework/cache/data delete all files and folders inside`

`Go to storage/framework/sessions delete all files inside`

`Go to storage/framework/views delete all files inside`


Now if you can run a php artisan, you should run this command.

`php artisan migrate`

If you don't know how, so option 2, login to you admin : yoursite.com/admin

After hit enter you will face a 500 error page. Don't worries just page this url to your browser

`yoursite.com/settings`

Then locate to Utilities -> Terminal

In the box type

`migrate --force`

Ok you are done