First ensure that all required third party dependencies have been downloaded:

```
$ third_party/stm/download
$ third_party/gcc-arm-embedded/download
```

Now generate ninja files for the STM projects and our normal setup:

```
$ ninja stm
$ ninja
```

Build our normal host binaries:

```
$ ninja -C out/ReleaseX64
```

Create a snapshot of a dart program, the program should NOT terminate in
the current setup.
```
$ out/ReleaseX64/dartino export test.dart to file snapshot
```

Convert the snapshot to an o file, the snapshot file _must_ be placed
in CWD otherwise the symbol names in the snapshot.o files are prefixed
with the path:

```
$ third_party/gcc-arm-embedded/linux/gcc-arm-embedded/bin/arm-none-eabi-objcopy -I binary -O elf32-littlearm -B arm snapshot out/DebugSTM/snapshot.o
```

Compile and flash the image onto the disco board:

```
$ ninja -C out/DebugSTM disco_dartino_flash
```

If this fails with `Error: libusb_open() failed with LIBUSB_ERROR_ACCESS`,

### Debugging

The debugger script used for `lk` can also be used here:

```
$ tools/lk/debug-image.sh --disco --gdb-embedded out/DebugSTM/disco_dartino.elf
$ fg
```

The `fg` command will bring GDB into the foreground ready to debug.

Press 'c' to continue execution, you should now be able to single step through
the interpreter.
