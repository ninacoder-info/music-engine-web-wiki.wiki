# Urgent hot fix for 1.2.2 (Can't install).

[install.php.zip](https://github.com/ninacoder-info/music-engine-web-wiki/files/5373308/install.php.zip)

Please download this file, extract then upload to root folder of the Project, overwrite the current one.

# Important note for customer using cPanel
If you just switch to php 7.4 using cPanel  MultiPHP Manager, please wait few hours for cPanel apply it completely (some report it take 2 hours) or contact your hosting support to make sure by restarting the server. Other wise script will show 500 error and you can't install.

## Drop me an email ninacoder2510@gmail.com if you having trouble with installing script.

# Troubleshooting

- Shared hosting. Can't upload image such as avatar and music ... proc_open Laravel error
Just open .env file in the root of project. change the PHP_PROC_OPEN=true to PHP_PROC_OPEN=false
- Can't upload song. Make sure you set the post max size to 128MB

<img width="1016" alt="Screen Shot 2020-10-14 at 01 56 39" src="https://user-images.githubusercontent.com/63708869/95903722-bf578d00-0dc0-11eb-8784-c33a4c4201e9.png">
