# Design of the Library

## General Architecture

## Design Decisions

### Flow Control

The library's flow-control implementation has been designed as follows:

* Given that the server manages only a single stream per client, the implementation considers only two flow-control window size values, a connection value and a stream value.

* The only flow-control window value considered when sending a `DATA` frame is the stream's.

* If the flow-control window size is insufficient (when sending a `DATA` frame), the server attempts to resume sending the `DATA` whenever it receives either a `SETTINGS` or `WINDOW_UPDATE` frame.

* Since the server currently only accepts `GET` method requests (`POST` isn't implemented), it won't send any `WINDOW_UPDATE` frames.

## Testing with `h2spec`

### Expected to pass

### Ignored tests

