# MPD

Music Player Daemon.

## See also

- [Music Player Daemon – musicpd.org](https://www.musicpd.org/)
- [YouTube – the dream music player, finally. - Bread on Penguins](https://www.youtube.com/watch?v=oTOu7VfXnl8)

---

## Installation

```sh
sudo pacman -Syu mpd
```

--

## Configuration

Inside `~/.config/mpd/mpd.conf`:

```conf
music_directory    "/home/unemotioned/Music/"
playlist_directory "/home/unemotioned/Music/Playlists/"
db_file            "/home/unemotioned/.local/share/mpd/database"

auto_update     "yes"
bind_to_address "127.0.0.1"
restore_paused  "yes"

audio_output {
    type "pipewire"
    name "PipeWire"
}
```

---

1. Download music with [mpd/yt-dlp.md](./yt-dlp.md)

2. Edit metadata with [mpd/eyed3.md](./eyed3.md)
   - Set album art for **M4A**(Apple Music) with
     [mpd/atomicparsley.md](./atomicparsley.md)

3. Create playlist and play them with [mpd/rmpc.md](./rmpc.md)
