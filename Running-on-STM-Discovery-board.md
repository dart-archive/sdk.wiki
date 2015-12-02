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
$ ninja -C out/DebugSTM
```

The `out/ReleaseSTM` and `out/DebugSTM` now contain a number of `.bin` files which can be flashed onto the device:

```
$ tools/lk/flash-image.sh --disco out/ReleaseSTM/disco_fletch.bin
```

There is also a build target for `disco_fletch` that flash the device directly:

```
$ ninja -C out/DebugSTM disco_fletch_flash
```

### Debugging

The debugger script used for `lk` can also be used here:

```
$ tools/lk/debug-image.sh --disco --gdb-embedded out/DebugSTM/disco_fletch.elf
$ fg
```

The `fg` command will bring GDB into the foreground ready to debug.