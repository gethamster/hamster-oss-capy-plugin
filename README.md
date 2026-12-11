# Hamster OSS plugin for Capy

The hamster-oss skill and session hooks for Capy, kit version `1a14a523415c+2f52b551`.
It holds no instance address and no secret: you pick your Hamster instance when you connect.

1. Open your instance's connect page (`https://<your instance>/connect.md?client=capy`) and
   follow it: it adds your instance's MCP server in Capy and installs the agent kit on this
   device with `hooks.py install --client capy --url <your instance>/mcp`.
2. In any Capy thread, add this plugin from its repository.
3. Approve its hooks for this device in Settings, Devices, Plugin hooks.

The hooks run the installed kit (`~/.hamster-oss/agent-kit/current/scripts/hooks.py`) and stay
quiet until it is installed and the checkout is one of your project's repositories.
This repository is published from oss-system `apps/studio/agent-kit` (`build_kit.py --capy-plugin`).
