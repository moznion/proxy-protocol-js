# Changelog

All notable changes of this library are documented in this file.

## v4.1.0

A backward-compatible release that has no security fixes.

### Changed

- `V1ProxyProtocolParseError`, `V1BinaryProxyProtocolParseError` and `V2ProxyProtocolParseError` extend `Error`. They are instances of `Error` and have a stack trace.
- `V1BinaryProxyProtocolParseError` is exported from the entry point.

### Documentation

- Added `SECURITY.md` that describes how to report a vulnerability.
- Fixed the package name and the class name in the example of parsing V1 protocol in README.

### Supported versions of Node.js

- The tests run on Node.js 12, 14, 16, 18, 20, 22, 24 and 26.
