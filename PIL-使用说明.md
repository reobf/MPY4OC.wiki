# PIL / Pillow 图像处理子集

`PIL` 已冻结在 MPY 引擎中，直接 `from PIL import Image` 即可使用，无需安装 Pillow、CPython 扩展或本机 Tcl/Tk。Java 在服务端无头处理像素；只有 `ImageTk.PhotoImage` 需要 Tk 显示器。它是兼容常用调用方式的子集，不是完整 Pillow。

## 十个模块

| 模块 | 已实现 |
| --- | --- |
| `Image` | `new/open/frombytes`、`size/width/height/mode`、`copy/crop/resize/thumbnail/transpose/convert`、`getpixel/putpixel/load`、`paste`、`getdata/putdata`、`getbands/getchannel/split/putalpha`、`point/histogram`、`tobytes/frombytes/save/close`；模块函数 `blend/alpha_composite/composite` |
| `ImageTk` | `PhotoImage(image, master=root)`、`PhotoImage(file=...)`、`PhotoImage(data=...)`、`PhotoImage(mode, size)`、`paste(image)`，以及继承的 Tk 图片操作 |
| `ImageDraw` | `Draw(image)`，`point/line/rectangle/ellipse/polygon`，填充、轮廓和线宽；模块函数 `floodfill(image, xy, value, border=None, thresh=0)`；`text/textbbox/textlength/multiline_text/multiline_textbbox`，锚点、对齐、描边 |
| `ImageColor` | `getrgb/getcolor`、CSS 颜色名、`#rgb/#rgba/#rrggbb/#rrggbbaa`、`rgb/rgba`、`hsl/hsv/hsb`；灰度转换 |
| `ImageOps` | `flip/mirror/grayscale/invert/posterize/solarize`、`expand/crop`、`contain/cover/pad/fit` |
| `ImageEnhance` | `Brightness/Contrast/Color/Sharpness(image).enhance(factor)`，RGBA 保留原透明度 |
| `ImageFilter` | `BoxBlur/GaussianBlur/UnsharpMask`、`Kernel`、`RankFilter/MinFilter/MaxFilter/MedianFilter`，以及 `BLUR/CONTOUR/DETAIL/EDGE_ENHANCE/EDGE_ENHANCE_MORE/EMBOSS/FIND_EDGES/SHARPEN/SMOOTH/SMOOTH_MORE` 预设 |
| `ImageChops` | `difference/lighter/darker/multiply/screen/overlay/hard_light/soft_light`、`add/subtract/add_modulo/subtract_modulo`、`invert/constant/duplicate/offset/blend/composite` |
| `ImageStat` | `Stat(image, mask=None)` 或 `Stat(histogram)`；逐通道 `count/sum/sum2/mean/median/rms/var/stddev/extrema` |
| `ImageFont` | `load_default(size=None)`、`truetype(file, size)`；字体的 `getbbox/getlength/getmetrics/getname/font_variant` |

图片模式为 `L`（8 位灰度）、`RGB`、`RGBA`。`load()` 返回可用 `pixels[x, y]` 读写的访问器；`getdata()` 返回像素列表，会额外占用内存。`putdata()` 暂不支持 `scale/offset`。`point()` 支持查找表或函数；`histogram(mask=None)` 支持同尺寸 L 掩码，非零位置计入统计，暂不支持 `extrema` 参数。

缩放常量可用 `Image.Resampling.NEAREST/LANCZOS/BILINEAR/BICUBIC/BOX/HAMMING`，也可用 `Image.NEAREST` 等旧写法。七种翻转/直角旋转常量位于 `Image.Transpose`，同样有模块级别名。`resize()` 默认 BICUBIC，`thumbnail()` 保持比例、不放大，并原地修改图片。

## 文件与存档

- 读取 PNG、JPEG、GIF 首帧和未压缩 BMP；调色板输入转换为 RGB 或 RGBA，不保留 P 模式。灰度 PNG 保留 L。
- 保存 PNG、JPEG、BMP。JPEG 支持 `quality=0..100`，RGBA 保存 JPEG/BMP 前要 `.convert('RGB')`。文件名可推断格式；`BytesIO` 等流应指定 `format='PNG'`。
- 路径通过标准 `open()` 访问 MPYOS 文件系统，相对路径按当前进程 cwd 解析，也支持挂载盘。没有 MPYOS 时，文件路径需要宿主安装 `io` 的文件后端；内存图片和 `BytesIO` 不需要文件后端。
- `open()` 立即解码，不保留文件句柄。传入的流不会被关闭，读取从流开头开始，流需要支持 `seek/read`。`save()` 不关闭调用者传入的流。
- 图片像素是 VM 管理的 bytearray，会计入内存占用并跟随 VM 存档恢复；像素访问器和绘图对象与原图片的关联也会保留。`close()` 释放该图片持有的缓冲，之后读写抛 `ValueError`。

## 显示与更新示例

下面可保存为 `/home/picture.py`，在 MPYOS 里用 `pythonw /home/picture.py` 启动。图片处理本身不需要屏幕，最后几行才创建 Tk 窗口。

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

`photo.paste()` 要求尺寸相同，会保留原 Tk 图片 ID，已引用它的 Label、Button 和 Canvas 自动更新。它传送一份像素副本；修改 PIL 图片后，需要再次调用 `paste()` 才会刷新显示。用完调用 `photo.delete()`，或销毁根窗口统一释放。PIL 的 `close()` 不会删除已经显示的 Tk 副本。

## 滤镜、统计与文字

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

`image.filter()` 返回新图片，接受滤镜实例或无参预设类。`ImageChops.offset()` 环绕移位，`constant()` 返回同尺寸 L 图片；双图运算要求模式相同，结果取两张图片共同的最小宽高。`ImageEnhance` 的因子 1 保留原图，0 返回对应的基准图，允许小于 0 或大于 1。

字体使用 Java 自带的 `Font`、`TextLayout`、Java2D，无需额外 Java 库，也无需安装 Pillow 或启动桌面窗口。`load_default()` 使用服务端 JRE 的逻辑字体 Dialog，默认大小 10；外观及字符覆盖取决于该 JRE 和系统字体。自定义字体使用 `ImageFont.truetype('/home/fonts/example.ttf', 20)`，也可传入 `BytesIO` 等可读取和定位的流。它支持 Java 能读取的 TTF/OTF；文件位于游戏内磁盘，路径按当前进程 cwd 解析，不搜索宿主系统字体目录。加载后会关闭自己打开的文件，调用者传入的流保持打开。

字体文件字节计入 VM 内存并随存档保存，恢复不需要重新读取原字体文件。需要中文时应提供含相应字形的字体；默认字体不保证包含中文字形。`FreeTypeFont` 是兼容 Pillow 的类名，底层仍为 Java。没有额外 JAR 依赖；极简 Linux 环境仍需满足 JRE 自身的字体运行环境要求。

文字默认抗锯齿，设置 `draw.fontmode = '1'` 可关闭（`'L'` 开启）。支持水平 `l/m/r` 和垂直 `a/t/m/s/b/d` 组合的两字符锚点，例如 `la`（默认）、`mm`、`ls`；多行支持 `spacing` 和 `align='left'/'center'/'right'`。`stroke_width/stroke_fill` 控制描边，`textbbox()` 返回包围框，`textlength()` 返回单行前进距离。字号、字距、行距、边缘和测量结果可能与 Pillow/FreeType 有差异，默认字体也不是 Pillow 自带字体。

## 支持边界

- 每张图片每边 1..1024，最多 524288 像素。编码文件最多 1 MiB；Tk 显示器仍有原有的图片数量和总像素限额。VM 的可用内存及单次分配限制可能先达到，例如 RGBA 原始像素需要 `宽 × 高 × 4` 字节，复制、缩放、解码还需要临时空间。
- Java 图像操作在一次宿主调用内完成，不在中间让出执行；不要在高频循环中反复处理大图。模糊半径 0..256；排序滤镜窗口为 1..31 的奇数，另有单次计算量限制；卷积核为 3×3 或 5×5。UnsharpMask 的 percent 为 0..1000，threshold 为 0..255。
- 缩放和滤镜可能有少量通道取整差异；椭圆、折线、宽轮廓和多边形采用 Java2D 光栅化，边缘可能与 Pillow 相差像素。矩形坐标包含终点。几何图形不提供抗锯齿开关，文字有独立的 `fontmode`。
- 裁剪边界取整；`fit()` 使用整数裁剪框，和 Pillow 的亚像素裁剪有差异。不支持 `bleed`、`reducing_gap`。零尺寸图片不支持。
- `floodfill` 按 Pillow 的规则填充四邻域区域，整张图一次完成，不逐像素消耗 ops。颜色除数值和元组外也可以写颜色名或 `#rrggbb`；RGBA 图片上用 3 元组时按不透明处理，Pillow 此时什么都不填。
- `ImageDraw` 只支持和图片相同的模式，不提供 RGB 图片上 RGBA 画笔的特殊混合模式；需要混合时使用 `alpha_composite` 或带掩码的 `paste`。
- 字体文件最多 4 MiB，字号 >0 且 ≤256；单次文字最多 4096 个 UTF-16 单元、256 行，行间距 0..1024，描边宽度 0..64，仍受 VM 内存限制。不支持字体集合选页、可变字体轴、RAQM、`direction/features/language`、彩色字形、位图字体、`getmask()` 的原生 ImagingCore 对象；复杂排版可能与 Pillow 不同。
- 不支持 `ModeFilter`、`Color3DLUT`、只适用于 mode 1 的逻辑图像运算、任意角度旋转/仿射变换、动画帧、EXIF/ICC 元数据、CMYK/16 位/浮点模式、原始编解码器参数和插件。未实现的选项会拒绝，不应假设完整 Pillow 脚本可以原样运行。

参考接口见 [Pillow Image](https://pillow.readthedocs.io/en/stable/reference/Image.html)、[ImageDraw](https://pillow.readthedocs.io/en/stable/reference/ImageDraw.html)、[ImageFont](https://pillow.readthedocs.io/en/stable/reference/ImageFont.html)、[ImageEnhance](https://pillow.readthedocs.io/en/stable/reference/ImageEnhance.html)、[ImageFilter](https://pillow.readthedocs.io/en/stable/reference/ImageFilter.html)、[ImageChops](https://pillow.readthedocs.io/en/stable/reference/ImageChops.html)、[ImageStat](https://pillow.readthedocs.io/en/stable/reference/ImageStat.html)。
