<!---
Copyright (c) 2015, the Fletch project authors. Please see the AUTHORS file
for details. All rights reserved. Use of this source code is governed by a
BSD-style license that can be found in the LICENSE.md file.
-->

# Hacking on verbs/actions

## Audience

This document is intended for developers of Fletch, not developers that use
Fletch.

## Terse overview

* Create a new action in [actions.dart](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/verbs/actions.dart)

* Always use `x-` prefix for new verbs that haven't been through UX review

* If you need a new target, modify [SentenceParser.internalParseTarget](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/driver/sentence_parser.dart)

* Add diagnostic messages to [messages.dart](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/messages.dart) and testable examples of the diagnostics to [message_examples.dart](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/message_examples.dart)

* The [run](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/verbs/run_verb.dart) verb is a great starting template for starting a new verb/action

* Yes, please add another top-level method to [developer.dart](https://github.com/dart-lang/fletch/blob/master/pkg/fletchc/lib/src/driver/developer.dart). We want this to eventually into a programatic API for fletch.