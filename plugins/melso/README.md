# Melso plugin

Local ChatGPT/Codex and Claude plugin for the existing fiscal MCP at
`https://mcp.melso.ai/mcp`. OAuth selects one autónomo or company. It packages
the connection and a fiscal workflow skill; it does not run a local backend.

## Install locally

Run these commands from the checkout containing this plugin and
`.agents/plugins/marketplace.json`. Another checkout or worktree does not
contain these files until the branch is brought into it:

```sh
codex plugin marketplace add .
codex plugin add melso@melso-local
```

Open the local **Melso** marketplace in the desktop app's Plugins directory
and enable Melso. The bundled server is named **Melso** (`melso`). Complete its OAuth connection, select the intended
fiscal company and refresh its tools. Start a new conversation if the current
one still has the previous catalog. Existing credentials for a different
company or MCP URL do not establish this connection.

Run setup or ask: “Connect Melso and confirm which company I am working in.”
Verify `company`, then ask for the tax calendar or open Gestiones. Connection
checks are read-only. Check that setup, plan and member permissions match the
selected company. Test writes only when the user requests the specific work.

## Package

```sh
python3 scripts/package-melso-plugin.py
```

The script validates the fiscal connection and packaged file paths and
creates a deterministic ZIP under ignored `release-bundle/`. Only the manifest,
MCP configuration, skill, approved icon and LICENSE enter the ZIP. The local marketplace,
repository documentation and credentials are not included. The ZIP also
regenerates the Codex manifests from the portable source so an update cannot
retain a previous server name or presentation.

The package uses the portable Agent Plugins manifests described in the
[official packaging guide](https://developers.openai.com/plugins/build/plugins).
Local installation does not publish it to the public directory. Public
submission still needs publisher and domain verification, review materials,
automated checks and OpenAI review.

## Claude

`.claude-plugin/plugin.json` and `.mcp.json` (HTTP transport) reuse the same
skill and icon. `scripts/package-melso-plugin.py --check` fails if the Claude
manifest drifts from `plugin.json`. Local install from this checkout:

```sh
claude plugin marketplace add .
claude plugin install melso@melso
```

`python3 scripts/package-melso-plugin.py --target claude` writes
`release-bundle/melso-claude-<version>.zip`. See `TESTING.md` for the
pre-upload checklist.
