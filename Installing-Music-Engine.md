- **Step 1:** Extract and Upload "Script" folder on to your hosting.
 
 Unzip the downloaded archive package. Rename the Script directory to your desired directory name and upload the directory to your web server through FTP or Control Panel.
 Requirements
   
- **Step 2:** Creating Database
 
 Create a database for MusicEngine through your server control panel. If your server has phpMyAdmin, then you can also create a database using phpMyAdmin.
 
- **Step 3:** Run Installation Wizard
 
 Go to your website address, then you'll see an installation wizard.
 
 ```Note: You should configure your web server's document / web root to be the public directory.```
 
 
 ```
 Note for nginx: Directories within the storage (storage/framework/views, storage/logs) and the bootstrap/cache directories should be writable by your web server or Application will not run.
```

## Admin Panel
 Admin panel is the place where you can manage all the music like genre, mood, album, artist, categories, pages, and much more. You can also customize the look of your site from the admin panel.
 
## Login
 To access the admin panel add /admin after your website address. For example if your website address is "www.example.com", then your admin panel is located at "www.example.com/admin".
