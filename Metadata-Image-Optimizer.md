## Features

Automatically converts images to a user-defined format, while also resizing all images above a maximum size.  
Users can modify a number of quality-related settings based on the format used to achieve a balance between size and image quality.  

If the source image is a `.ico` file (common for icons, depending on the source) this extension will also extract the largest version of the image as source for the conversion, which is something Playnite itself has problems with.

Supported game image types:
* Background
* Cover
* Icon

Supported output formats:
* JPG - A lossy format with decent quality. **Does not support transparency!**
* PNG - A lossless format with transparency support. Will output the largest images.
* WebP (Lossy) - The lossy version of this format will output smaller images than JPG that still have transparency support. **Default settings are relatively slow, making the app look like it has stopped working for a few seconds!**

## Examples

The examples below use the default conversion settings, which are set up to give rougly comparable image quality.  
Note that lossy formats will never look as good as the lossless source PNG!

Cover: 
| JPG | WebP |
| :---: | :---: |
| <img src="https://github.com/UrbanCMC/PlayniteExtensions/assets/9725089/fa5d1fba-1a2e-4d7c-9a07-212ed6c46a74" width="256"> | <img src="https://github.com/UrbanCMC/PlayniteExtensions/assets/9725089/c6f52d47-d997-46f1-85e8-b7fa48384e0c" width="256"> |
| 143 KB | 108 KB |

Icon:

| PNG | WebP |
| :---: | :---: |
| <img src="https://github.com/UrbanCMC/PlayniteExtensions/assets/9725089/cca9b9bc-eeeb-44e3-84c4-045e56c4cc7d" width="128"> | <img src="https://github.com/UrbanCMC/PlayniteExtensions/assets/9725089/06d226ab-ef9f-433a-bfc9-f5c4be18af3e" width="128"> |
| 25 KB | 6 KB |