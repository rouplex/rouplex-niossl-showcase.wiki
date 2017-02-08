Welcome to the rouplex-niossl-showcase wiki!

This project aims at showing how to use the rouplex-niossl library.

It contains a simple SSLClient which can be used to connect and then send and receive data to a remote server as well as a simple SSLServer which echoes back lines of text received by connected clients.

Both SSLServer and SSLClient are configurable to communicate in plain, or ssl, or even start in plain and switch later to ssl.

Both can make use of classic SSLSocket and SSLServerSocket implementations, or SSLSelector, SSLSocketChannel, SSLServerSocketChannel for higher performance.
