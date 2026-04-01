# Demo HTTP MCP

This marketplace entry is a **template**: the MCP server is distributed as a **container image**. You run it locally with Podman; Goose connects to it over HTTP (`streamable_http`).

## Run the server

Replace `IMAGE` with the image you build or publish for this MCP server. Map the container’s MCP HTTP port to a free port on the host (example uses **8765** on both sides):

```bash
podman run --rm -p 8765:8765 IMAGE
```

If the process listens on a different port inside the container, adjust the mapping, for example:

```bash
podman run --rm -p 8765:8080 IMAGE
```

That maps host `8765` → container `8080`.

## Goose

After the container is listening, apply `config.fragment.yaml` to your Goose `config.yaml` (see marketplace apply skill). The URI assumes the default host port **8765** and path **`/mcp`**—change them to match your run command and server.

## Image

For a greenfield demo, build and tag your own image (e.g. `localhost/demo-http-mcp:latest`) and substitute it for `IMAGE` above. The catalog does not ship a binary server; it only documents how to run and wire the extension.
