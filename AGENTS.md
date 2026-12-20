# For agents

This repository describes the OpenGame Game UI Database. To use the database, do not read files from this repository: ask the live service.

**MCP (best):** a remote HTTP server at `https://gui.opengame.io/mcp`, no key. Tools: `search_screens`, `search_sets`, `get_set`, `get_screen`, `get_gameplay_video`, `get_my_library` (with an OpenGame token), `list_types`.

**CLI:** `npx @opengamehq/cli gui search <words>`; `gui types`, `gui sets`, `gui set <slug>`, `gui videos`, `gui get <set> [--video]`, and `gui library` after `opengame login`.

**HTTP:** `https://gui.opengame.io/v1` lists every endpoint. Start with `GET /v1/types` to learn the valid filter values, then `GET /v1/search?q=<game or words>&type=<screen type>`.

**How to answer a request for UI reference**

1. Work out what kind of screen is wanted (`type`: `hud`, `inventory`, `main-menu`, `map`, `settings` and 24 more) and, if a game or a look was named, pass it as `q` or `style`.
2. Search. Each result has `image` (1920 × 1080), `image_960`, `image_480` and `page`. A value the server did not use comes back in `not_understood` with `did_you_mean`: search again with the suggestion.
3. Look at a candidate before recommending it: `get_screen` returns the picture.
4. Give the person the `page` address to open and the `image` address for the file.

5. For motion, every set has a six-second gameplay clip: `get_gameplay_video`, or `video` on a set.

**Terms:** free to use, except reselling the pictures or clips themselves. All rights in the games named as inspiration belong to their owners.
