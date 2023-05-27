# For Beginners
Use the context menu to customize the hotkeys.

Important functions you should know: **[Moving canvas](#moving-canvas)** , **[Zooming canvas](#zooming-canvas)**, **[Undo](#undo-last-action)**, **[Reset zoom](#reset-zoom)** and **[Fullscreen mode](#fit-to-screen)**

# Default hotkeys:

**Shift + click or wheel (hold)** - Move canvas

**F (hold)** - Move canvas 

**Shift + "+" or Shift + "-"** - Scale canvas ( numpad keys also work )

**Shift + wheel** - Scale canvas

**Ctr + wheel** - Change brush size

**S** - Zoom in on the canvas so that it fits into the screen

**R** - Reset Zoom.

**Q** - Open/Close color panel

**T** - Open color panel right above the mouse. The mouse should be in the image area

**A** - Enable dropper

**O** - Overlap all elements and back

**Ctr-Z** - Undo last action

**C** - Toggle mask transparency mode ( Works only in Inpaint )

**V** - Toggle brush transparency mode  ( Works only in Inpaint )

# Features
1 - You can fix the color bar wherever you want, for this purpose point the mouse on the place you want and press "T" and then every time you press "Q" the color bar will open in this place. If you click on the button in the right corner, the panel will reset and work as it should.

2 - If you zoom in on a picture that is too wide to fit in the window, pressing "S" will magnify it to full screen width without the scroll bar.

3 - You can add a white outline to the brush to better see its borders. You can turn it on in the context menu. It works only in Inpaint.

4 - You can select the color of the mask in Inpaint and the color of all your lines will change to the color of the mask

# Extension possibilities
## Context menu <a name="context-menu"></a>

This application has a context menu that is called by **Right mouse button** , you must click in the image field in **Inpaint, Sketch, Inpaint Sketch**

In the context menu you can:
1) Change the hotkeys as you like
2) Adjust the degree of transparency

https://user-images.githubusercontent.com/22278673/230694818-6cb0e66f-b30d-4923-82f1-f434193d67f4.mp4


## Moving canvas <a name="moving-canvas"></a>


### Move via shift <a name="move-via-shift"></a>
You can move canvas with **shift + wheel (hold)** 

https://user-images.githubusercontent.com/22278673/236589316-61267f90-eb9f-4169-b09e-2f29b3869465.mp4

<br />

### Move via hotkey <a name="move-via-hotkey"></a>
You also can move via hotkey **F** 

https://user-images.githubusercontent.com/22278673/230693840-2796973a-68eb-425e-8b1f-741d67046604.mp4

<br />

## Zooming canvas <a name="zooming-canvas"></a>
Zoom to where the mouse is pointing

You can zoom canvas with **shift + wheel** 

https://user-images.githubusercontent.com/22278673/236589299-75097937-4f37-4373-8466-e70301dce53b.mp4

<br />

### Zoom via keys <a name="zoom-via-keys"></a> 

If you don't have a mouse or don't want to zoom with the wheel, you can also use **Shift + "+"** and **Shift + "-"** (Numpad also works) to zoom in and out

https://user-images.githubusercontent.com/22278673/230693976-18680edb-332a-45dd-8119-0804494f6937.mp4

<br />

### Fullscreen mode <a name="fit-to-screen"></a>
You can immediately zoom in on the image so that it fits into your screen on **S**.

https://user-images.githubusercontent.com/22278673/230694112-d4633df7-88ab-45c7-a950-d300b6071388.mp4


## Controls <a name="controls"></a> 

Keys that allow you to control the state of canvas

### Reset zoom <a name="reset-zoom"></a> 

You can quickly reset the zoom on the **R** key

https://user-images.githubusercontent.com/22278673/230694270-55ef6aa9-cd82-4e1a-a553-7f01cfb2c439.mp4

### Toggle overlap elements <a name="toggle-overlap-elements"></a> 

You can enable overlapping of elements, on the key **O** so that nothing disturbs you

https://user-images.githubusercontent.com/22278673/230694310-6f856cc5-5fdc-4a68-8edb-c6f78c9840ba.mp4

### Undo last action <a name="undo-last-action"></a>

You can quickly undo the last action on **Ctr+Z**

In the latest update you can now undo lines in a canvas that you have dragged through the buttons (in Sketch or Inpaint Sketch), only the undo hottkey works (Ctr+z by default)

https://user-images.githubusercontent.com/22278673/230695848-f77e790f-3169-4ff2-8403-8ce2a1d00685.mp4

### Adjust brush size <a name="adjust-brush-size"></a> 

You can quickly adjust the brush size with **Ctr+wheel**

https://user-images.githubusercontent.com/22278673/230694713-8990ffe4-c650-4542-bffb-8b5bc269f434.mp4

### Fast open color panel <a name="fast-open-color-panel"></a> 

You can quickly on **Q** open the color bar and select a color or dropper

https://user-images.githubusercontent.com/22278673/230694370-776ea55e-02ab-43f4-9d2a-d6047724bdeb.mp4

### Open color panel under mouse <a name="open-color-panel-under-mouse"></a> 

If you get too close to the image or if you don't want to reach the default location of the color box you can open it right next to the mouse. Press the **T** key 

https://user-images.githubusercontent.com/22278673/230694442-4048601b-b2b7-4a29-ae41-f34c1dc09772.mp4

### Enable dropper, you can pick color from img <a name="enable-dropper"></a>  

You can quickly select any color with the dropper in Sketch and Inpaint Sketch (Default key is "A")

https://user-images.githubusercontent.com/22278673/233508255-c91391e3-425a-44f5-8b0c-2ee506508560.mp4

## Mask transparency <a name="mask-transparency"></a> 

You can't draw in transparency mode, otherwise there is a chance that one of the lines will be cancelled. Turn off mask transparency mode when you draw. This mode is not stable yet, work will be done to improve it.

You can adjust the mask and brush transparency in the **context menu**.

### Canvas transparency <a name="canvas-transparency"></a> 

On the **C** hotkey you can turn on the transparency mode of the mask.

https://user-images.githubusercontent.com/22278673/235007645-9c1820a4-4c8e-46fa-9bf8-ca7cadf59aa2.mp4

### Brush transparency <a name="brush-transparency"></a> 

On the **V** hotkey you can turn on the transparency mode of the brush.

https://user-images.githubusercontent.com/22278673/230694636-8acb8104-8f64-4860-b394-0fad0006cb12.mp4

## Extra <a name="extra"></a> 

### Button to get the dimensions of the image <a name="get-img-dem"></a> 

Automatic1111 made this button native in webui 1.3, so I removed my solution from webui 1.3 and higher

https://user-images.githubusercontent.com/22278673/234133537-b83bba34-5747-4cfe-8688-d3a3d5693631.mp4

### Filling the canvas with color <a name="fill-canvas"></a> 

You can fill the canvas with brush color for easy editing if you need to paint from scratch

https://user-images.githubusercontent.com/22278673/235522812-8834d7c1-3a8f-410c-899a-e514b85fcde4.mp4
