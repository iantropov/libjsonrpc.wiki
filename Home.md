LibJSONRPC - a library for JSON-RPC web interface with asynchronous invoking of methods and various types of transport protocols for JSON-RPC payload data

Library features:
* full support of [JSON-RPC 2.0 specification](http://www.jsonrpc.org/specification)
* asynchronous invoking of registered methods - this allows to made asynchronous calls in registered methods (e.g. asynchronous read/write operations) 
* various kinds of transports for JSON-RPC payload data (HTTP, TCP or WebSocket)
* flexible design of the library, that allow developers to implement and use their own transports
* fast parse by using FSMs - its compilied by Ragel ([Ragel State Machine Compiler](http://www.complang.org/ragel/))
* support of encrypted connections (via TLS/SSL) [OpenSSL library](http://www.openssl.org/)
* correctness of the working of the library veryfied by [C Check](http://check.sourceforge.net/) - for unit tests and [Valgrind](http://valgrind.org/) for detecting memory leaks and profiling 

This library depends on:
* libevent library with version < 2.0 [http://libevent.org/](http://libevent.org/)
* addition to the libevent library [https://github.com/iantropov/libevent0](https://github.com/iantropov/libevent0)
* library that implements WebSocket protocol [https://github.com/iantropov/libws](https://github.com/iantropov/libws)
* OpenSSL library - for support encrypted connections

How to use library - [Usage of libJSONRPC](https://github.com/iantropov/libjsonrpc/wiki/Usage-of-libjsonrpc)