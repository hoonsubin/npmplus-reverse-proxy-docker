# NPMplus Reverse Proxy Container

This is a docker compose file for the [ZoeyVid's fork of Nginx Proxy Manager](https://github.com/ZoeyVid/NPMplus).

Most of the configurations are done via the web interface, so I only included the custom config files.

The container is meant to be used with a custom IP bind, which in my case, will be the Tailnet IP so the reverse proxy can be used within a private mesh net.

- [NPM Docs](https://nginxproxymanager.com/guide/)
