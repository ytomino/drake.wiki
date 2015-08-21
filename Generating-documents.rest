.. contents::

Generating "Extended features" page
===================================

The [[Extended features|Extended]] page of this wiki is generated from source code.

::

 cd examples/
 make build/ext_doc # compile examples/ext_doc.adb to the executable file build/ext_doc
 build/ext_doc > Extended.rest

And, copy and paste the restructured text to this wiki.

Some special comments are parsed by ext_doc.

``--  modified`` and ``--  extended`` show next one entity to output.

``--  extended from here`` shows all entities from its location to end of a package or a private parts.
