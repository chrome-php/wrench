# CHANGELOG


## 1.10.0 (UPCOMING)

* Allow the client to connect without sending an `Origin` header
* Make the origin parameter of `Protocol::getRequestHandshake()` and `Protocol::getDefaultRequestHeaders()` nullable


## 1.9.3 (2026-11-25)

* Fix failed connections and stalled reads on secure connections
* Fix handshakes whose response arrives in more than one read
* Fix frames received together with the handshake response being lost
* Fix the server closing connections when a read returns no data
* Fix accepting secure connections on PHP 8
* Fix `getLastError` throwing on PHP 8
* Fix payloads of `"0"` being dropped
* Add support for PHP 8.6


## 1.9.2 (2026-07-06)

* Reject handshake request lines with a bare line feed ending or a non-literal HTTP version
* Match `server_ssl_` socket option keys to the true end of input
* Pass explicit trim characters ahead of the PHP 8.6 trim default change


## 1.9.1 (2026-07-06)

* Fix `waitForData` crash when the socket is disconnected


## 1.9.0 (2026-07-06)

* Add an optional wait for data to `receive()`


## 1.8.1 (2026-07-06)

* Prevent blocking on empty `fread()` calls


## 1.8.0 (2025-12-27)

* Add support for PHP 8.5


## 1.7.1 (2025-05-01)

* Fix size 65536 HybiFrames
* Use `random_bytes` function to generate masks


## 1.7.0 (2024-11-06)

* Add `Client::getSocketResource` method
* Add support for PHP 8.4


## 1.6.0 (2024-03-17)

* Add support for PHP 8.3


## 1.5.0 (2023-03-11)

* Made response header parsing more robust
* Improve the handshake exception message
* Use `random_bytes` to generate handshake keys


## 1.4.0 (2023-02-27)

* Dropped PHP 7.3 support


## 1.3.0 (2022-08-28)

* Official support for PHP 8.2


## 1.2.0 (2022-03-30)

* Official support for PHP 8.1


## 1.1.0 (2021-12-07)

* Added support for `psr/log` 2 and 3


## 1.0.0 (2021-08-15)

* Initial release
