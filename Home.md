# Creating Custom Flags

Custom flags are supported by simply dropping the `.png` of your custom flag image into the flag item's folder, next to the item's respective `item_info.json` file. Only `.png` images are supported.

All flag variants support custom textures, however empty flag items exist specifically to be filled with custom textures. Without custom textures, they remain as plain white flags.

Custom flag textures must follow this format:

<img width="200" height="200" alt="format" src="https://github.com/user-attachments/assets/836d922a-4fc5-4c5a-9bf3-2a6ac9a3e9b2" />

The green flag zone is the area that the flag cloth is mapped onto, which is modeled for 3:2 flags. For flags with aspect ratio shorter than 3:2, extra transparent padding may be added on the top and bottom of the flag. For flags with aspect ratio taller than 3:2, transparent padding must be added to the right, with the flag sticking to the left side of the canvas.

The resulting aspect ratio of the image should be 1:1, with the aforementioned flag zone at 3:2 on the center. Recommended resolution is 512x512, to balance between texture size and image quality.

The following are examples of flags with aspect ratios taller and shorter than 3:2, respectively.

<img width="200" height="200" alt="exampleshortlengthflag" src="https://github.com/user-attachments/assets/34523e6a-d6da-4337-adc7-af935260a7c6" /> 
<img width="200" height="200" alt="exampleshortheightflag" src="https://github.com/user-attachments/assets/215766c7-369f-4206-85f7-27e3c807a53d" />


