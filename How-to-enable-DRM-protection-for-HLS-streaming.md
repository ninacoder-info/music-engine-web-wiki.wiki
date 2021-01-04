You need to enabled SSL on your site (https)

CD to your project public folder (not pubic_html, it is in the project file)

Make sure you installed opensll

run 

`$ openssl rand 16 > enc.key`


After done, run this

`$ openssl rand -hex 16`


You will get a key file like this

`ecd0d06eaf884d8226c33928e87efa33`


Now create enc.keyinfo (in public folder too)

`$ vim enc.keyinfo`

The file content should look like

    https://yoursite.com/enc.key
    /home/nina/public_html/public/enc.key   <~~~ should be the full path to enc.key file
    ecd0d06eaf884d8226c33928e87efa33


Now, Go to Admin -> Settings -> Music, enabled the DRM option

<img width="885" alt="Screen Shot 2020-10-19 at 17 49 24" src="https://user-images.githubusercontent.com/63708869/96441250-7033b100-1233-11eb-9cd6-f3e70534b8ff.png">


NOTE: if you are using s3 to store your HLS conversion, you have to config 

    [
        {
            "AllowedHeaders": [],
            "AllowedMethods": [
                "GET"
            ],
            "AllowedOrigins": [
                "*"
            ],
            "ExposeHeaders": []
        }
    ]

<img width="914" alt="Screen Shot 2021-01-05 at 00 46 49" src="https://user-images.githubusercontent.com/63708869/103563541-862a4700-4eef-11eb-83d1-0b1c74c2b02c.png">


Save.