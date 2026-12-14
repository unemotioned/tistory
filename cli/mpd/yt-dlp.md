# yt-dlp

A feature-rich command-line video/audio downloader.

## See also

- [GitHub – yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)

## Table of contents

- [Installation](#installation)
- [Download](#download)
- [Extract audio](#extract-audio)
- [Configuration](#configuration)

---

## Installation

```sh
sudo pacman -Syu yt-dlp
```

---

## Download

```sh
yt-dlp "<video-url>"
```

Example:

<!-- yt-dlp https://www.youtube.com/watch?v=jNQXAC9IVRw -->

```sh
yt-dlp https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

> [!TIP]
> Play it once to check the quality.

### Flag

Use `-k` flag to keep both **WEBM** and **MP4**.

```sh
yt-dlp <video-url> -k
```

---

## Extract audio

```sh
yt-dlp -x --audio-format mp3 "<URL>"
```

- `-x`: Extract audio.
- `--audio-format`: Specify filetype.

---

## Configuration

To guarantee output in **MP4** format.

Inside `~/.config/yt-dlp/config`:

```txt
-f "bv[ext=mp4]+ba[ext=m4a]/b[ext=mp4]"
--merge-output-format mp4
```

And just run:

```sh
yt-dlp "<video-url>"
```
