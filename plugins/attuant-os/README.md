# Attuant OS for Antigravity

Use your Attuant Hub account to work with the boards, Finance reports, Content brands, and CX activity your company grants you access to. The plugin connects to `https://hub.attuant.com/mcp` and uses the Hub's OAuth sign-in.

From a checkout of the distribution source, validate and install the plugin at `plugins/attuant-os`:

```sh
agy plugin validate --strict ./plugins/attuant-os
agy plugin install ./plugins/attuant-os
```

For an extracted release archive, use the directory containing `plugin.json` instead. Open `/mcp` in Antigravity to check the connection and finish browser sign-in when prompted. Choose the company you intend to work in. Ask **“List the boards I can access in my current company”** to verify access. Your connected tools depend on the company, the granted OAuth scope, and your role in each product.

[Connector setup](https://hub.attuant.com/boards/integrations/mcp) · [Privacy policy](https://hub.attuant.com/boards/legal/privacy) · [Terms of service](https://hub.attuant.com/boards/legal/terms) · [Support](https://attuant.com/contact/)
