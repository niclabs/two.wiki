# `two`'s API

## Configuration Macros

### Max buffers size

`HTTP2_MAX_HBF_BUFFER`

`HTTP2_MAX_BUFFER_SIZE`

### Default settings values
`DEFAULT_HEADER_TABLE_SIZE`

`DEFAULT_ENABLE_PUSH`

`DEFAULT_MAX_CONCURRENT_STREAMS`

`DEFAULT_INITIAL_WINDOW_SIZE`

`DEFAULT_MAX_FRAME_SIZE`

`DEFAULT_MAX_HEADER_LIST_SIZE`

## Library Functions

```{C}
int two_server_start(unsigned int port);

int two_register_resource(char *method, char *path, http_resource_handler_t handler);

void two_server_stop(two_close_cb close_cb);

http_resource_handler_t resource_handler_get(char *method, char *path);

int resource_handler_set(char *method, char *path, http_resource_handler_t handler);
```
