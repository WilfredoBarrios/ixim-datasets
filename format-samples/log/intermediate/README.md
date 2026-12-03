# Web server with requests

Log · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

Testing a monitoring dashboard needs requests with a believable method, path and status code. Random logs mix a DELETE on an image or a 204 response with a body.

- Web access template (Apache Combined): IP, path, status code, referer and agent.
- GET method on read-only paths.
- IPs from ranges reserved for documentation: never a real person's.

Open `web-server-with-requests.log.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
