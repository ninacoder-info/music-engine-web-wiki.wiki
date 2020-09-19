How can I get API Key, Auth Domain and Database URL from my Firebase account?
=============================================================================

**For obtaining API Key, Auth Domain **and** Database URL  follow below mention steps:**

**For New User**

**Step 1 :** Go to [Firebase.com](https://firebase.google.com)

**Step 2 :** If you have a Firebase account, **Sign in**, else **create an account![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1895b736e5.png)**

**Step 3 :** Click on **Get Started ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//189642da3a.png)** 

**Step 4 :** Click on **Create a Project![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1897120deb.png)**

**Step 5 :** Enter **Project name** and **tick mark the **checkbox** to accept Firebase terms.![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//19941c7ca1.png)**

**Step 6 :** Click on **Continue![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//199509ae27.png)**

**Step 7 :** Select **"Set up Google Analytics for my project"** and click on **Continue![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//2219a0d260.png)**

**Step 8 :** Open Configure Google Analytics **dropdown menu** **and tick mark the **checkbox** to accept both the terms and conditions.![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1996ba84c1.png)**

**Step 9 :** Click on **Create Project![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//19974d3716.png)**

**Step 10 :** Click on ****Continue**  
![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1904a3011a.png)**

**Step 11 :** Click on **Add Firebase to your web app ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1905cea821.png)** 

**Step 12 :** Enter **App nickname**

**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1564098589.png)**

**Step 13 :** Click on **Register app**

**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//15650377fe.png)**

**Step 14 :** Here is your **apiKey, authDomain **and** databaseURL**. Copy appropriate keys and paste them in **My Apps >> Editor >> Messenger>> Enter** **apiKey, authDomain** and **databaseURL** section and click on **Continue to Console**

![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//179943a7c0.png)

 **Step 15 :** Click on **Database![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//19079e53e9.png)**

**Step 16 :** In **Real time Database ,** Click on ****Create database .**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//5130c6436.png)**

**Step 17 :** Click on **Enable ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//514afeff3.png)** 

**Step 18 :** Click on **Rules ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//2272c592c8.png)** 

**Step 19 :** Delete the entire code ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//257377170.png) 

**Step 20 :** Now enter the following code, and click on **Publish**

{ "rules": { ".read": "true", ".write": "true" } }

  
![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//546c94c90.png)**Step 21 :** Click on **Storage** from left menu.**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//547c72d7b.png)Step 22 :** click on **Get Started![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//2259fcf730.png)**

**Step 23 :** Click on **Next![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//226004e5ad.png)**

**Step 24 :** Click on **Done![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//226103c14a.png)**

**Step 25 :** Switch to **Rules** tab![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//50443f060.png)**Step 26 :** Add **"|| request.auth == null"** at the last in to the code**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//548d4ad4d.png)Step 27 :** The code(same as into below image), then click on **Publish** button![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//551fa9bf8.png)

**For Existing user  :**

**Step 1 :** Go to [Firebase.com](https://firebase.google.com)

**Step 2 :** If you have a Firebase account, **Sign in**, else **create an account![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1895b736e5.png)**

**Step 3 :** Click on **Get Started ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//189642da3a.png)** 

**Step 4 :** Click on **Add Project![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//22183a2799.png)**

**Step 5 :** Enter **Project name![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1898b91026.png)**

**Step 6 :** Click on **Continue![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1899d846c1.png)**

**Step 7 :** Select **"Set up Google Analytics for my project"** and click on **Continue![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//2219a0d260.png)**

**Step 8 :** Open Configure Google Analytics **dropdown menu![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//19019618f9.png)**

**Step 9 :** Choose your **Google Analytics account** or create a new account, and click on **Create Project![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1903bee406.png)**

**Step 10 :** Click on ****Continue**  
![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1904a3011a.png)**

**Step 11 :** Click on **Add Firebase to your web app ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1905cea821.png)** 

**Step 12 :** Enter **App nickname**

**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//1564098589.png)**

**Step 13 :** Click on **Register app**

**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//15650377fe.png)**

**Step 14 :** Here is your **apiKey, authDomain **and** databaseURL**. Copy appropriate keys and paste them in **My Apps >> Editor >> Messenger>> Enter** **apiKey, authDomain** and **databaseURL** section and click on **Continue to Console**

![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//179943a7c0.png)

 **Step 15 :** Click on **Database![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//19079e53e9.png)**

**Step 16 :** In **Real time Database ,** Click on ****Create database .**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//5130c6436.png)**

**Step 17 :** Click on **Enable ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//514afeff3.png)** 

**Step 18 :** Click on **Rules ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//22582877d4.png)** 

**Step 19 :** Delete the entire code ![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//257377170.png) 

**Step 20 :** Now enter the following code, and click on **Publish**

{ "rules": { ".read": "true", ".write": "true" } }

  
![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//546c94c90.png)**Step 21 :** Click on **Storage** from left menu.**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//547c72d7b.png)Step 22 :** click on **Get Started![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//2259fcf730.png)**

**Step 23 :** Click on **Next![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//226004e5ad.png)**

**Step 24 :** Click on **done![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//226103c14a.png)**

**Step 25 :** Switch to **Rules** tab![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//50443f060.png)**Step 26 :** Add **"|| request.auth == null"** at the last in to the code**![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//548d4ad4d.png)Step 27 :** The code(same as into below image), then click on **Publish** button![](https://snappy.appypie.com/ckeditor/plugins/imageuploader/uploads/faqs//551fa9bf8.png)