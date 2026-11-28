# Use Earthquake Watch with your assistant

Find recent USGS earthquakes near a place and unpack the event record behind a headline or felt report.

## ChatGPT and Codex

[Download the ChatGPT and Codex package](https://raw.githubusercontent.com/OpZero-sh/earthquake-watch-plugin/downloads/earthquake-watch.zip). It includes the product skills, remote connection and product icon.

For a publisher or developer setup, open the OpenAI developer dashboard, choose **Upload plugin**, upload the one-connection ZIP and connect the declared MCP endpoint. People with an existing directory listing can install it directly in ChatGPT. The service is OAuth-protected: select OAuth and complete its browser sign-in with a free OpZero account, which you can create on the sign-in screen. The builder is not in this repository. To rebuild the archives, clone [OpZero-sh/plugins](https://github.com/OpZero-sh/plugins) beside this checkout and run `python3 ../plugins/tools/build_openai.py dist` from this checkout.

[OpenAI package guide](https://developers.openai.com/plugins/build/plugins) · [Upload and connection setup](https://developers.openai.com/plugins/deploy/submission)

## Claude

In Claude Code run `/plugin marketplace add OpZero-sh/plugins`, then `/plugin install earthquake-watch@opzero`. In Claude chat or Cowork, add the OpZero marketplace if available to your account and connect the services in the installed plugin’s **Connectors** tab. Sign in with a free OpZero account when Claude opens the sign-in page, or choose Sign Up there.

## Grok Build

From a checkout of this repository, run `grok plugin validate .` and `grok plugin install .`. View installed capabilities with `grok plugin details earthquake-watch`. Grok Build reads the Claude-compatible plugin, its skills and MCP configuration. [Grok Build plugins](https://docs.x.ai/build/features/skills-plugins-marketplaces)

## Grok API

Preview a request locally with Python 3. The example script is not in this repository. Clone [OpZero-sh/plugins](https://github.com/OpZero-sh/plugins) beside this checkout and run the command below from this checkout. Add `XAI_API_KEY` in your environment and omit `--dry-run` to send it. Use `--model` to select a model enabled for your account. The hosted service requires an OpZero sign-in, so a live request is refused unless it carries an OpZero access token issued for this endpoint; the example does not add one. The example requests a focused set of product tools; its tool list is in [grok-servers.json](integrations/grok-servers.json).

```sh
python3 ../plugins/tools/grok_example.py --dry-run 'Was that an earthquake?'
```

[Remote MCP tools in the xAI API](https://docs.x.ai/developers/tools/remote-mcp)

## Muse Code

From the repository root, validate and install the native plugin. Approve its MCP connection, then start a new Muse session. The service requires a free OpZero account, so the client must complete MCP OAuth sign-in.

```sh
muse plugins validate .
muse plugins install .
muse plugins approve earthquake-watch
```

[Muse Code plugins](https://meta-models.github.io/muse-code-sdk/next/guides/plugins/reference/manifest/)
