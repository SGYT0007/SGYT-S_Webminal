# SGYT's Webminal

Web-based SSH/SFTP terminal client for secure server management from your browser.

Live at: [term.slayergamer.eu.org](https://term.slayergamer.eu.org)
Main site: [slayergameryt.eu.org](https://slayergameryt.eu.org)

## Building, running locally

`docker-compose up`

This will compile the WebAssembly SSH/SFTP client, proxy component for WebSocket tunneling, and nginx web server.
Includes Prometheus and Grafana for connection monitoring, plus a test SSH container for development.

## Testing

For testing, docker-compose sets up an SSH daemon in a separate container. After running `docker-compose up`, open http://localhost:8080 and use:
- Host: `testssh`
- User: `root` 
- Password: `root`

### Testing Webauthn

After building the project and creating a webauthn key copy the displayed public key to the `ssh_conf/authorized_keys` file and start the testopenssh service in the docker compose if you have not started it yet. User name is `linuxserver.io` hostname: `testopenssh` port: `2222`.  

## Project structure

* nginx: web server config, Dockerfile for building the wasm ssh/sftp client
* proxy: golang proxy service for tunneling tcp connections through websocket
* web: source of the ssh, sftp wasm client, and the httml for the frontend

### Filemanager UI

The filemanager is based on [forked version](https://github.com/hullarb/angular-filemanager)) of [angular-filemanager](https://github.com/joni2back/angular-filemanager). The fork replaces the backend api calls with calls to the wasm sftp client.
The fork has to be built separately and copied to the *web/html/node_modules* directory.
