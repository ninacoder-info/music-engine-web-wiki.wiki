
## Please backup your site before doing the update, you can backup your website by use Backup feature in admin section.

## Make sure you has set the php.ini max_execution_time to 300 (minimum)

# How to upgrade from version 2.x.x to 2.x.x

Delete the file located at `storage/app/self-updater-new-version`

Enter your admin http://yoursite.com/admin/upgrade and follow the instruction to update your website to version 2.x.x



# How to upgrade from version 1.x.x to 2.0.0

## Step 1
Download this file and upload to your config/ folder.

[self-update.php.zip](https://github.com/ninacoder-info/music-engine-web-wiki/files/5488250/self-update.php.zip)

Delete the file located at `storage/app/self-updater-new-version`
 
## Step 2
Enter your admin http://yoursite.com/admin/upgrade and follow the instruction to update your website to version 2.0.x

## Step 3

After the updater show the message "Update success".

Please download this file.

[app.php.zip](https://github.com/ninacoder-info/music-engine-web-wiki/files/5504731/app.php.zip)

Now, download this file, upload to config/app.php

Download this file and upload to your config/ folder.

[option]

Open folder boostrap/cache and delete all files in there.

## Step 4
You don't have to follow this step if you don't want to enable automation feature on your site.

Open .env, head to bottom of the file.

Add following lines

    SPOTIFY_CLIENT_ID=
    SPOTIFY_CLIENT_SECRET=

## Step 5 (option)
If you are going to use landing page, you should download the patch from codecanyon, locate public/skins/default/images and upload all missing images.

DONE



To prevent update from overwrite your project file, edit config/self-update.php, in there in you special file or folder you dont want to be overwritten.
