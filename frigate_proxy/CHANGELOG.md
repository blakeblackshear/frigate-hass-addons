### 1.7

- Update the base image, which calls the Supervisor over its Unix socket
- Drop support for `armhf`, `armv7` and `i386`, which the new base image no longer supports

### 1.6

- Refresh add-on with updated base image and nginx

### 1.5

- Add `proxy_pass_real_ip` option

### 1.4

- Add support for HTTPS upstream servers
  Note the breaking change to configuration which requires the protocol to be
  specified in the server configuration: `http://frigate.local:5000` instead of
  `frigate.local:5000`.

### 1.3

- Set side panel name to Frigate

### 1.2

- Switch to debian base

### 1.1

- Allow access to side panel for non-admins

### 1.0

- Initial release
