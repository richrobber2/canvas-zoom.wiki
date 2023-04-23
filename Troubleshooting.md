# The extension does not work

**The extension works from a webui version of March 25 and higher. Please check if you are up to date, you can find out if you are on the latest version here**

![image](https://user-images.githubusercontent.com/22278673/231107869-10ea7414-5d37-4738-a684-f4af858da784.png)

Also if you see this inscription you also need to update

![image](https://user-images.githubusercontent.com/22278673/233856860-bb60f01a-4aee-4936-826d-1d42f95d385b.png)

As of 11.04, the latest version in the screenshot above. If the version is different from the one in the screenshot, update webui manually via **git pull**

## Google collab
2)If you use google collab, check the box that says webui version, for example in fast_stable_diffusion_AUTOMATIC1111 , this checkbox downloads an older version of webui

![image](https://user-images.githubusercontent.com/22278673/231109052-b0588e3b-5b07-4116-8c27-413b0a708103.png)

You can also check the webui version at the bottom of webui

![image](https://user-images.githubusercontent.com/22278673/231109511-cca041fe-9640-4f6b-a572-e9b9b8332f21.png)


# The webui is lagging a lot

The problem is that your scale in the browser is not 100%, check that you have 100%

https://user-images.githubusercontent.com/22278673/231111357-dbfdfa11-6b97-4ae8-aa71-ca538a36782a.mp4

# The movement key ( F ) is stuck

Check if you have the **"Automatically search the page text when typing"** setting enabled in your browser and turn it off. 

You can also use mouse+wheel(hold) to move.

# I deleted the extension, but some elements of the extension remain
1) in powershell or cmd Go to the folder `stable-diffusion-webui\venv\Scripts`
2) Enter the following commands

  `activate`

 `pip uninstall gradio`

  `pip install gradio==3.23.0`