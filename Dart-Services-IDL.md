# Dart Services Interface Definition Language

This page describes the Interface Definition Language used for describing Fletch
VM Services. Services implemented in this language are compiled with the
`servicec` compiler provided with Fletch. For details on how to use Services on
[Android](Dart-Services-on-Android) or [iOS](Dart-Services-on-iOS), refer to the
linked pages.

For a quick example, see
[todomvc_service.idl](../tree/master/samples/todomvc/todomvc_service.idl).

## Overview

The IDL language was designed for communication performance. It is meant to feel
familiar to system programmers and behave in an intuitive way. The language is
inspired by systems such as
[Protocol Buffers](https://github.com/google/protobuf) and
[Cap'n Proto](https://capnproto.org/).

A `service.idl` file contains one or multiple definitions of services. They are
declared with the `service` keyword followed by an identifier and a list of
supported functions. This list is enclosed in curly braces.

Each function is declared by specifying its return type (primitive, string,
list, structure, or a pointer to a structure), followed by an identifier and a
list of formal arguments. This list is enclosed in parenthesis.

The list of formal arguments is either empty, or a real list, where each
argument has a primitive type and an identifier, or it is just a *single*
pointer to a structure, which in turn is specified by the name of the structure,
followed by a star (\*), followed by an identifier (see
[footnote 1](#user-content-footnotes)).

As for services, structures are defined at the top level. They are declared with
the `struct` keyword followed by an identifier and a list of fields. This list
is enclosed in curly braces, and each of the fields has a type (similar to a
function), followed by an identifier. In addition, it is allowed that one of the
fields is a union (see [footnote 2](#user-content-footnotes)). If another
structure is specified as one of the fields, it is directly 'embedded' into the
current one, meaning that the list of the fields of the other structure is
simply copied over.

A union is a group of fields that share the same data storage. They are
specified by using the `union` keyword followed by an identifier and a
list of the fields. The fields are the same as for structures, with the
exception that nested unions are not allowed. 
Because of this, it is not allowed to have a cyclic definition of structs or to
nest unions(either directly or indirectly via a structure). Cyclic definitions
and union nesting can be achieved by using a pointer to a structure.

The primitive types supported by the Service IDL are: `void,` `bool,` `uint8,`
`uint16,` `uint32,` `uint64,` `int8,` `int16,` `int32,` and `int64`. It is
important to note that fields can have the type `void,` where the use case for
this is to implement a empty value for a union. The string type is declared
by the `String` keyword, and the list type is declared by `List<T>`, where T is
the type of the elements of the list and can be either a primitive type, a
string, or a structure. Only homogeneous lists are allowed.

Finally, identifiers can contain alpha-numerical symbols or an underscore, and
should start with a letter. They cannot be any of the mentioned keywords, and
should be unique within their scope. Single line comments are allowed and they
start with a double forward slash (//).

### Footnotes

1. If multiple structures need to be passed as arguments this can be achieved by
   'boxing': enclosing the arguments in a structure and passing a pointer to it.
2. If multiple unions need to be included, this can also be done by boxing.

## Examples

 * [buildbot_service.idl](../tree/master/samples/buildbot/buildbot_service.idl).
 * [todomvc_service.idl](../tree/master/samples/todomvc/todomvc_service.idl).

## BNF specification

The following is a relaxed BNF specification of the IDL, together with side
conditions specified in square brackets.

```
<idl> ::= (<service> | <struct>)* [must contain at least one <service> definition]

<service> ::= service <identifier> { <function>* }

<struct> ::= struct <identifier> { <field>* <union> <field>* }

<function> ::= <return-type> <identifier>(<formals>);

<return-type> ::= <primitive> | <struct-pointer-type>

<formals> ::= <empty> | <primitive-formals-list> | <struct-formal>

<primitive-formals-list>
 ::= <primitive> <identifier>
   | <primitive> <identifier>, <primitive-formals-list>

<struct-formal> ::= <struct-pointer-type> <identifier>

<union> ::= union { <field>* }

<field> ::= <type> <identifier>;

<type> ::= <primitive> | <string-type> | <list-type> | <struct-type> | <struct-pointer-type>

<primitive> ::= void | bool | uint8 | uint16 | uint32 | uint64 | int8 | int16 | int32 | int64

<string-type> ::= String

<list-type> ::= List< <list-inner-type> >

<list-inner-type> ::= <primitive> | <string-type> | <struct-type>

<struct-type> ::= <identifier> [where <identifier> is declared by a <struct> definition]

<struct-pointer-type> ::= <struct-type>\*

<identifier> ::= [a-zA-Z][a-zA-Z0-9_]* [where <identifier> is not in <keyword>]

<keyword> ::= ...
```
