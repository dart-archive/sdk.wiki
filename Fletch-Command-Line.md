<!---
Copyright (c) 2015, the Dartino project authors. Please see the AUTHORS file
for details. All rights reserved. Use of this source code is governed by a
BSD-style license that can be found in the LICENSE.md file.
-->

# The `fletch` command-line application

## Audience

This document is intended for developers of Fletch, not developers that use
Fletch.

## Introduction

The primary way to interact with the Fletch VM is via the `fletch`
command. This command communicates with a persistent process that does all the
heavy lifting.

The `fletch` command (via the persistent process) takes care of things like:

* Compiling a program

* Running and debugging programs on a Fletch VM

## Architecture overview

As mentioned above, the `fletch` command communicates with a persistent
process.

The `fletch` command is a C++ program
([src/tools/driver/main.cc](https://github.com/dart-lang/fletch/blob/master/src/tools/driver/main.cc)). It's
meant to be a simple as possible and simply forward stdio and signals to the
persistent process via a socket.

The persistent process is a Dart program
([driver_main.dart](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/driver/driver_main.dart)).

The persistent process comprises a main isolate and several worker isolates.

The main isolate listens for incoming connections from the `fletch` command,
and may use a worker isolate to complete the requested task.

The command-line API revolves around a concept of
[verbs](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/verbs/README.md),
such as `help`, `create`, `compile`, `show`, `debug`, etc. The list of verbs
can be found in
[verbs.dart](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/verbs/verbs.dart),
or with this command line:

<pre><code>$ <strong>fletch help all</strong>
   debug [command]
             Perform a debug command, or if none are specified start an
             interactive debug session

   help      Display this information.
             Use 'fletch help all' for a list of all actions

   show      List things or show information about a thing

   compile-and-run [options] dartfile
             Compile and run dartfile in a temporary session.  This is a
             provisionary feature that will be removed shortly

   shutdown  Terminate the background fletch compiler process

   create    Create something

   compile file FILE
             Compile file named FILE

   attach tcp_socket [HOST:]PORT
             Attach to Fletch VM on the given socket

   x-run     Run the compiled code on the Fletch VM

   x-end session NAME
             End the named session
</code></pre>


## Sessions

The `fletch` command (really, the persistent processs) supports multiple
sessions. Each session can be attached to a separate Fletch VM, which would
enable a user to test multiple devices simultaneously. It's also important for
taking advantage of multiple cores during testing. Currently, session
management is explict, but we plan to make it implicit.

Here's an example of a complete session:

First we need a session

<pre><code>$ <strong>./out/DebugIA32Clang/fletch create session my_session</strong>
Created session 'my_session'.
</code></pre>

Then we need to start the Fletch VM:

<pre><code>$ <strong>./out/DebugIA32Clang/fletch-vm</strong>
Waiting for compiler on <em>127.0.0.1:61745</em>
</code></pre>

Copy the socket address (`127.0.0.1:61745` in the above example) and open a new
terminal window:

<pre><code>$ <strong>./out/DebugIA32Clang/fletch attach tcp_socket <em>127.0.0.1:61745</em> in session my_session</strong>
Connected to Fletch VM on TCP socket 61757 -> 61745
</code></pre>

We have now attached the Fletch VM to the session we just created.

We can now compile a program and run it on the Fletch VM:

<pre><code>$ <strong>./out/DebugIA32Clang/fletch compile file hello.dart in session my_session</strong>
Compiled 'hello.dart' to 3572 commands
$ <strong>./out/DebugIA32Clang/fletch x-run in session my_session</strong>
</code></pre>

For now, the Fletch VM's output will appear in the window where you started it.

Finally, end the session:

<pre><code>$ <strong>./out/DebugIA32Clang/fletch x-end session my_session</strong>
Ended session 'my_session'.
</code></pre>

## Debugging the persistent process

To debug the persistent process, we need to start it manually. Normally it's
started automatically by the `fletch` command. The easiest way to find the
proper list of command-line arguments is by looking at the running process. We
have built a tool to make this easier:

<pre><code>$ <strong>./out/DebugIA32Clang/fletch</strong>
   debug [command]
             Perform a debug command, or if none are specified start an
             interactive debug session

   help      Display this information.
             Use 'fletch help all' for a list of all actions

   show      List things or show information about a thing
$ <strong>./tools/persistent_process_info.sh -k</strong>
Persistent Fletch process 32541:
<em>./out/DebugIA32Clang/dart -c --packages=pkg/fletchc/.packages package:fletchc/src/driver/driver_main.dart ./.fletch</em>
</code></pre>

Now start the persistent process in a separate terminal window:

<pre><code>$ <strong><em>./out/DebugIA32Clang/dart -c --packages=pkg/fletchc/.packages package:fletchc/src/driver/driver_main.dart ./.fletch</em></strong>
/var/folders/00/0q250000h01000cxqpysvccm002w8m/T/fletch_drivers9Sxjh/socket
</code></pre>

It prints one line which is the socket it is listening to. Don't worry about
that, it also saved it in `./.fletch` so the next `fletch` command will know
where to find it.

### Debug by printing

Most of the code in the persistent process run inside a zone that sends output
back to the C++ client (the `fletch` command). So if you want to print
something to the terminal window of the persistent process, the best way is to
ensure Zone is imported:

    import "dart:async" show
        Zone;

And print through the root zone:

    Zone.ROOT.print("FISK");

## Testing

If you have launched the persistent process as described above, you should
remember to disable automatic killing of it when running `test.py`: process):

<pre><code>$ <strong>./tools/test.py -j1 -rfletchc --kill-persistent-process=0</strong>
</code></pre>

In the above example, we've also limited testing to the `fletchc` runtime (the
`-r` option selects runtimes), and no parallel tasks (the `-j` option specifies
the number of tasks that can run in parallel). Whether or not `-j1` and
`-rfletchc` are the right options depends on the situation.
