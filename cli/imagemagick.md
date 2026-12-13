# ImageMagick

Image editing cli tool.

## See also

- [GitHub – ImageMagick](https://github.com/ImageMagick/ImageMagick)

## Table of contents

- [Inspect image](#inspect-image)
- [Change format](#change-format)
- [Rotate](#rotate)
- [Resize](#resize)
- [Change quality](#change-quality)

---

## Inspect image

Get image size and properties:

```sh
magick identify input.png
```

---

## Change format

Changing file format.

```sh
magick input.jpg output.png
```

> [!NOTE]
> The `convert` command has been deprecated.

---

## Rotate

```sh
magick input.jpg -rotate 90 output.png
```

---

## Resize

Fit inside the frame with no distortion:

```sh
magick input.png -resize 512x512 output.png
```

Overwrite the original by using the same name:

```sh
magick input.png -resize 512x512 input.png
```

Force to exact size:

```sh
magick input.png -resize 512x512! output.png
```

Resize only if larger than the target:

```sh
magick input.png -resize 512x512\> output.png
```

---

## Change quality

Change image quality:

```sh
magick input.png -quality 85 input.png
```
