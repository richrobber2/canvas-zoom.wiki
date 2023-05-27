# The extension does not work

**The extension supports webui version [1.1](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.1.0), [1.2](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.2.0),[1.3](https://github.com/AUTOMATIC1111/stable-diffusion-webui/releases/tag/v1.3.0) And the [March 25 version](https://github.com/AUTOMATIC1111/stable-diffusion-webui/commit/22bcc7be428c94e9408f589966c2040187245d81)**

if you see this inscription you also need update webui or gradio.

![image](https://user-images.githubusercontent.com/22278673/233856860-bb60f01a-4aee-4936-826d-1d42f95d385b.png)

If you have a webui other than auto1111, you need to check the version of gradio for the extension to work, it should be 3.23 or higher.
You can check the version of gradio in requirements_versions.txt file in the root folder.

![image](https://github.com/richrobber2/canvas-zoom/assets/22278673/51a689e5-cc9d-440e-84db-7345ebccaf37)

## Google collab
2)If you use google collab, check the box that says webui version, for example in fast_stable_diffusion_AUTOMATIC1111 , this checkbox downloads an older version of webui

![image](https://user-images.githubusercontent.com/22278673/231109052-b0588e3b-5b07-4116-8c27-413b0a708103.png)

You can also check the webui version at the bottom of webui

![image](https://user-images.githubusercontent.com/22278673/231109511-cca041fe-9640-4f6b-a572-e9b9b8332f21.png)

The gradio version must be higher than or equal to 3.23

# The webui is lagging a lot

The problem is that your **scale in the browser or windows is not 100%**, check that you have 100%

https://user-images.githubusercontent.com/22278673/231111357-dbfdfa11-6b97-4ae8-aa71-ca538a36782a.mp4

# The extension does not update

For some reason sometimes the extension does not update if you click the check for updates button, to fix the problem delete the **canvas-zoom folder** in **extensions folder** and install it again via the Extensions tab

# The movement key ( F ) is stuck

Check if you have the **"Automatically search the page text when typing"** setting enabled in your browser and turn it off. 

You can also use mouse+wheel(hold) to move.

# I deleted the extension, but some elements of the extension remain
1) in powershell or cmd Go to the folder `stable-diffusion-webui\venv\Scripts`
2) Enter the following commands

  `activate`

 `pip uninstall gradio`

  `pip install gradio`