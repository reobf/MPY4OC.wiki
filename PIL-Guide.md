# PIL / Pillow image-processing subset

`PIL` is frozen into the MPY engine: `from PIL import Image` works directly, with no Pillow install, CPython extensions or native Tcl/Tk. Pixels are processed headlessly by Java on the server; only `ImageTk.PhotoImage` needs a Tk display. It is a subset compatible with common usage, not the whole of Pillow.

## Ten modules

| Module | Implemented |
| --- | --- |
| `Image` | `new/open/frombytes`, `size/width/height/mode`, `copy/crop/resize/thumbnail/transpose/convert`, `getpixel/putpixel/load`, `paste`, `getdata/putdata`, `getbands/getchannel/split/putalpha`, `point/histogram`, `tobytes/frombytes/save/close`; module functions `blend/alpha_composite/composite` |
| `ImageTk` | `PhotoImage(image, master=root)`, `PhotoImage(file=...)`, `PhotoImage(data=...)`, `PhotoImage(mode, size)`, `paste(image)`, and the inherited Tk image operations |
| `ImageDraw` | `Draw(image)`, `point/line/rectangle/ellipse/polygon` with fill, outline and width; module function `floodfill(image, xy, value, border=None, thresh=0)`; `text/textbbox/textlength/multiline_text/multiline_textbbox` with anchors, alignment and stroke |
| `ImageColor` | `getrgb/getcolor`, CSS color names, `#rgb/#rgba/#rrggbb/#rrggbbaa`, `rgb/rgba`, `hsl/hsv/hsb`; grayscale conversion |
| `ImageOps` | `flip/mirror/grayscale/invert/posterize/solarize`, `expand/crop`, `contain/cover/pad/fit` |
| `ImageEnhance` | `Brightness/Contrast/Color/Sharpness(image).enhance(factor)`; RGBA keeps its original transparency |
| `ImageFilter` | `BoxBlur/GaussianBlur/UnsharpMask`, `Kernel`, `RankFilter/MinFilter/MaxFilter/MedianFilter`, and the presets `BLUR/CONTOUR/DETAIL/EDGE_ENHANCE/EDGE_ENHANCE_MORE/EMBOSS/FIND_EDGES/SHARPEN/SMOOTH/SMOOTH_MORE` |
| `ImageChops` | `difference/lighter/darker/multiply/screen/overlay/hard_light/soft_light`, `add/subtract/add_modulo/subtract_modulo`, `invert/constant/duplicate/offset/blend/composite` |
| `ImageStat` | `Stat(image, mask=None)` or `Stat(histogram)`; per-channel `count/sum/sum2/mean/median/rms/var/stddev/extrema` |
| `ImageFont` | `load_default(size=None)`, `truetype(file, size)`; fonts have `getbbox/getlength/getmetrics/getname/font_variant` |

Image modes are `L` (8-bit grayscale), `RGB` and `RGBA`. `load()` returns an accessor for reading and writing `pixels[x, y]`; `getdata()` returns a list of pixels and takes extra memory. `putdata()` does not support `scale/offset` yet. `point()` takes a lookup table or a function; `histogram(mask=None)` accepts an L mask of the same size and counts the positions where it is non-zero, without the `extrema` argument.

Resampling constants are available as `Image.Resampling.NEAREST/LANCZOS/BILINEAR/BICUBIC/BOX/HAMMING` and in the older `Image.NEAREST` style. The seven flip and right-angle rotation constants are in `Image.Transpose`, with module-level aliases too. `resize()` defaults to BICUBIC; `thumbnail()` keeps the aspect ratio, never enlarges, and changes the image in place.

## Files and saves

- Reads PNG, JPEG, the first frame of GIF, and uncompressed BMP. Palette images become RGB or RGBA; P mode is not kept. Grayscale PNG stays L.
- Saves PNG, JPEG and BMP. JPEG supports `quality=0..100`; convert RGBA with `.convert('RGB')` before saving JPEG or BMP. The format comes from the file name; for streams such as `BytesIO`, pass `format='PNG'`.
- Paths go through the standard `open()` on the MPYOS file system: relative paths follow the current program's cwd, and mounted disks work. Without MPYOS, file paths need a host that installed a file backend for `io`; images in memory and `BytesIO` need no file backend.
- `open()` decodes at once and keeps no file handle. A stream you pass in is not closed; reading starts from its beginning, so it must support `seek/read`. `save()` does not close a stream you pass in.
- Pixels are VM-managed bytearrays: they count towards memory use and come back with a VM snapshot, and pixel accessors and drawing objects stay attached to their images. `close()` releases the image's buffer, after which reads and writes raise `ValueError`.

## Showing and updating an image

Save this as `/home/picture.py` and start it in MPYOS with `pythonw /home/picture.py`. Image processing needs no display; only the last lines create a Tk window.

```python
from PIL import Image, ImageDraw, ImageTk, ImageOps
import tkinter as tk

image = Image.new('RGB', (128, 80), '#182030')
draw = ImageDraw.Draw(image)
draw.rectangle((8, 8, 119, 71), outline='gold', width=2)
draw.ellipse((40, 16, 88, 64), fill='orange')
image.save('/home/picture.png')

root = tk.Tk()
root.title('PIL demo')
photo = ImageTk.PhotoImage(image, master=root)
tk.Label(root, image=photo).pack()

def flip():
    image.paste(ImageOps.mirror(image))
    photo.paste(image)

tk.Button(root, text='Flip', command=flip).pack()
root.mainloop()
```

`photo.paste()` needs an image of the same size and keeps the Tk image ID, so Labels, Buttons and Canvas items that show it update by themselves. It sends a copy of the pixels; after changing the PIL image, call `paste()` again to refresh the display. Call `photo.delete()` when done, or destroy the root window to release everything. PIL's `close()` does not delete a Tk copy that is already on screen.

## Filters, statistics and text

```python
from PIL import Image, ImageDraw, ImageFont, ImageEnhance, ImageFilter, ImageStat

image = Image.new('RGB', (240, 100), '#203040')
draw = ImageDraw.Draw(image)
font = ImageFont.load_default(22)
draw.text((120, 50), 'Hello MPY', font=font, fill='gold', anchor='mm', stroke_width=1, stroke_fill='black')
image = ImageEnhance.Brightness(image).enhance(1.2)
image = image.filter(ImageFilter.GaussianBlur(0.5))
print(ImageStat.Stat(image).mean)
image.save('/home/text.png')
```

`image.filter()` returns a new image and accepts a filter instance or a preset class without arguments. `ImageChops.offset()` wraps around, and `constant()` returns an L image of the same size; two-image operations need the same mode, and the result takes the smaller width and height of the two. In `ImageEnhance`, factor 1 keeps the original and 0 returns the base image; values below 0 or above 1 are allowed.

Fonts use Java's own `Font`, `TextLayout` and Java2D, with no extra Java library, no Pillow install and no desktop window. `load_default()` uses the server JRE's logical font Dialog at size 10 by default; its look and character coverage depend on that JRE and the system fonts. For your own font, use `ImageFont.truetype('/home/fonts/example.ttf', 20)`, or pass a readable, seekable stream such as `BytesIO`. TTF and OTF files Java can read are supported; the file lives on an in-game disk, its path follows the current program's cwd, and host system font directories are never searched. A file the loader opened itself is closed after loading; a stream you pass in stays open.

Font bytes count towards VM memory and are saved with the snapshot, so restoring does not need the original font file. For Chinese text, supply a font with those glyphs; the default font is not guaranteed to have them. `FreeTypeFont` is a Pillow-compatible class name; Java still does the work. No extra JAR is needed, but a minimal Linux system must still meet the JRE's own font requirements.

Text is antialiased by default; set `draw.fontmode = '1'` to turn it off and `'L'` to turn it back on. Two-letter anchors combine horizontal `l/m/r` with vertical `a/t/m/s/b/d`, such as `la` (the default), `mm` or `ls`; multi-line text supports `spacing` and `align='left'/'center'/'right'`. `stroke_width/stroke_fill` draw an outline, `textbbox()` returns the bounding box, and `textlength()` returns the advance of one line. Sizes, kerning, line spacing, edges and measurements may differ from Pillow/FreeType, and the default font is not Pillow's bundled font.

## Limits

- Each image is 1..1024 pixels on a side and at most 524288 pixels. Encoded files are at most 1 MiB; a Tk display keeps its own limits on the number of images and their total pixels. VM memory and the single-allocation limit may be reached first: raw RGBA pixels need `width × height × 4` bytes, and copying, resizing and decoding need temporary space.
- A Java image operation finishes inside one host call without yielding, so do not process large images over and over in a tight loop. Blur radius is 0..256; rank filter windows are odd sizes 1..31 with a separate work limit; kernels are 3×3 or 5×5. UnsharpMask takes percent 0..1000 and threshold 0..255.
- Resizing and filters may round some channels differently; ellipses, polylines, wide outlines and polygons are rasterized by Java2D, and their edges may be a pixel off from Pillow. Rectangle coordinates include the end point. Shapes have no antialiasing switch; text has its own `fontmode`.
- Crop boxes are rounded to integers; `fit()` uses an integer crop box, unlike Pillow's sub-pixel crop. `bleed` and `reducing_gap` are not supported, nor are zero-size images.
- `floodfill` fills the 4-connected region by Pillow's rules and does the whole image at once, with no ops spent per pixel. Besides numbers and tuples, colors can be names or `#rrggbb`; an RGB tuple on an RGBA image is treated as opaque, where Pillow fills nothing.
- `ImageDraw` only draws in the image's own mode, with no special blending of an RGBA ink on an RGB image; for blending, use `alpha_composite` or `paste` with a mask.
- Font files are at most 4 MiB and sizes above 0 and up to 256; one text call takes up to 4096 UTF-16 units and 256 lines, line spacing 0..1024 and stroke width 0..64, still within VM memory. Font collections, variable font axes, RAQM, `direction/features/language`, color glyphs, bitmap fonts and the native ImagingCore object from `getmask()` are not supported; complex text layout may differ from Pillow.
- `ModeFilter`, `Color3DLUT`, logical operations that only apply to mode 1, rotation by arbitrary angles and affine transforms, animation frames, EXIF/ICC metadata, CMYK/16-bit/float modes, raw codec parameters and plugins are not supported. Unsupported options are refused; do not expect a full Pillow script to run unchanged.

API references: [Pillow Image](https://pillow.readthedocs.io/en/stable/reference/Image.html), [ImageDraw](https://pillow.readthedocs.io/en/stable/reference/ImageDraw.html), [ImageFont](https://pillow.readthedocs.io/en/stable/reference/ImageFont.html), [ImageEnhance](https://pillow.readthedocs.io/en/stable/reference/ImageEnhance.html), [ImageFilter](https://pillow.readthedocs.io/en/stable/reference/ImageFilter.html), [ImageChops](https://pillow.readthedocs.io/en/stable/reference/ImageChops.html), [ImageStat](https://pillow.readthedocs.io/en/stable/reference/ImageStat.html).
