# Dart Services on Android

This page describes how to setup an Android project that uses a
service written in Dart that runs on the Fletch VM.

You may find an existing example of setting up an Android enabled app in the
[TodoMVC sample](http://github.com/dart-lang/fletch/tree/master/samples/todomvc).
In particular, the
[compile.sh](http://github.com/dart-lang/fletch/tree/master/samples/todomvc/android/compile.sh)
script performs the steps described below.

## Compile your service

To compile your service you need a working Dart installation and a
checkout of the fletch repository. Generate the Dart, Java and JNI
sources for your service using the service compiler:

```
[<FLETCH_DIR>]$ dart tools/servicec/bin/servicec.dart \
    --out=<SERVICE_DIR> <SERVICE_DIR>/<SERVICE>_service.idl
```

Among the generated files is the `<SERVICE_DIR>/java` directory
that will contain the necessary Java and JNI sources to build the
Fletch VM for the specified service.

## Building the fletch library

To build a shared library for the Fletch VM that is capable of
executing a service written in Dart on an Android device you need
the Android NDK. Change to the directory with the generated Java
code and invoke `ndk-build` to compile the Fletch VM into a shared library.

```
[<SERVICE_DIR>]$ cd <SERVICE_DIR>/java
[<SERVICE_DIR>/java]$ NDK_MODULE_PATH=. ndk-build
```

The resulting shared libraries are located in
`<SERVICE_DIR>/java/libs/<ARCH>/libfletch.so`

## Setup your Android project to use your service

Create an Android application, eg, using Android Studio.

Copy over the Fletch Java files:

```
[<SERVICE_DIR>]$ mkdir -p <PROJECT_DIR>/app/src/main/java/fletch
[<SERVICE_DIR>]$ cp -R java/fletch/*.java <PROJECT_DIR>/app/src/main/java/fletch/
[<SERVICE_DIR>]$ mkdir -p <PROJECT_DIR>/app/src/main/jniLibs
[<SERVICE_DIR>]$ cp -R java/libs/* <PROJECT_DIR>/app/src/main/jniLibs/
```

## Build your service snapshot

Implement your Dart service by subclassing the abstract class
generated from your idl description. Say you call your implementation
file `<SERVICE>.dart`. Compile your Dart service implementation to a
snapshot:

```
[<FLETCH_DIR>]$ mkdir -p <PROJECT_DIR>/app/src/main/res/raw
[<FLETCH_DIR>]$ dart \
  -c --packages=.packages \
  -Dsnapshot="<PROJECT_DIR>/app/src/main/res/raw/<SERVICE>.snapshot" \
  tests/fletchc/run.dart "<SERVICE_DIR>/<SERVICE>.dart"
```

Now write some Java code to interact with your service from Android.

Here is an example setup that fires up a fletch service and interacts with it on load:

```java
// app/src/main/java/com/<CORP>/fletch/<SERVICE>.java

package com.<CORP>.fletch.<SERVICE>;

import android.app.Application;

import java.io.IOException;
import java.io.InputStream;

import fletch.FletchApi;
import fletch.FletchServiceApi;
import fletch.<SERVICE>Service;

public class <SERVICE> extends Application {

  private void startDartServiceThread() {
    // Load snapshot and start dart code on a separate thread.
    InputStream snapshotStream =
        getResources().openRawResource(R.raw.<SERVICE>_snapshot);
    try {
      int available = snapshotStream.available();
      byte[] snapshot = new byte[available];
      snapshotStream.read(snapshot);
      Thread dartThread = new Thread(new DartRunner(snapshot));
      dartThread.start();
    } catch (IOException e) {
      System.err.println("Failed to start Dart service from snapshot.");
      System.exit(1);
    }
  }

  private void startFletchService() {
    // Load the library containing the fletch runtime
    // as well as the jni service code.
    System.loadLibrary("fletch");

    // Setup fletch and the service API.
    FletchApi.Setup();
    FletchServiceApi.Setup();

    // Tell fletch which library to use for foreign function lookups.
    FletchApi.AddDefaultSharedLibrary("libfletch.so");

    startDartServiceThread();

    // Setup the service.
    <SERVICE>Service.Setup();

    // Interact with the service
    <SERVICE>Service.foo();

    // Tear down the service, service API and Fletch.
    <SERVICE>Service.TearDown();
    FletchServiceApi.TearDown();
    FletchApi.TearDown();
  }

  @Override
  public void onCreate() {
    startFletchService();
  }
}
```

Where the DartRunner is implemented as:

```java
// app/src/main/java/com/<CORP>/fletch/<SERVICE>/DartRunner.java

package com.<CORP>.fletch.<SERVICE>;

import fletch.FletchApi;

public class DartRunner implements Runnable {
  DartRunner(byte[] snapshot) {
    this.snapshot = snapshot;
  }

  @Override
  public void run() {
    FletchApi.RunSnapshot(snapshot);
  }

  byte[] snapshot;
}
```