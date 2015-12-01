First ensure that all required third party dependencies have been downloaded:

```
$ third_party/stm/download
$ third_party/gcc-arm-embedded/download
```

Now generate ninja files for the stm projects:

```
$ ninja stm
```

And build

```
$ ninja -C out/ReleaseSTM
```

The `out/ReleaseSTM` now contain a number of `.bin` files which can be flashed onto the device

```
$ tools/lk/flash-image.sh --disco out/ReleaseSTM/disco_fletch.bin
```
