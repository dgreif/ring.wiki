## Homebridge Audio Support

To use audio with the `homebridge-ring` plugin, you must have `ffmpeg` installed with the `libfdk_aac` library.  Starting in version `7.2.0`, a pre-built copy of ffmpeg is automatically installed with `homebridge-ring`.  This is made possible by using the [`ffmpeg-for-homebridge`](https://www.npmjs.com/package/ffmpeg-for-homebridge) node module, which supports _most_ environments out of the box, but not all.  See https://www.npmjs.com/package/ffmpeg-for-homebridge#supported-platforms for the full list of supported platforms.   If your operating system is not supported by `ffmpeg-for-homebridge`, or if you prefer to build ffmpeg on your own, find your operating system below and run the suggested commands.  

Once you have `ffmpeg` with `libfdk_aac` installed on your homebridge server, you can set the `ffmpegPath` in your config to point to your new binary.  Once that is done, you should be able to receive audio in your camera streams. 

### Raspbian Linux:

```
curl -Lfs https://github.com/oznu/ffmpeg-for-homebridge/releases/download/v0.0.1/ffmpeg-raspbian-armv6l.tar.gz | sudo tar xzf - -C / --no-same-owner
```

### Debian / Ubuntu Linux:

```
curl -Lfs https://github.com/oznu/ffmpeg-for-homebridge/releases/download/v0.0.1/ffmpeg-debian-$(uname -m).tar.gz | sudo tar xzf - -C / --no-same-owner
```

### macOS:

```
curl -Lfs https://github.com/oznu/ffmpeg-for-homebridge/releases/download/v0.0.1/ffmpeg-darwin-x86_64.tar.gz | sudo tar xzfm - -C / --no-same-owner
```

### Windows:

Install `ffmpeg.exe` from [ffmpeg-for-homebridge](https://github.com/oznu/ffmpeg-for-homebridge), found on the [releases page](https://github.com/oznu/ffmpeg-for-homebridge/releases/latest).

### Docker-Homebridge:

ffmpeg, with libfdk-aac audio support is included in this [image](https://github.com/oznu/docker-homebridge).

### Other Platforms:

If you are running homebridge on a different platform, you will need to research how to build ffmpeg.  The most important part is that you include `--enable-libfdk-aac` when building `ffmpeg` to enable the `libfdk_aac` codec.

