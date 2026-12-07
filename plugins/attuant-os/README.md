# Attuant OS for Antigravity

Use your Attuant Hub account to work with the boards, Finance reports, Content brands, and CX activity your company grants you access to. The plugin connects to `https://hub.attuant.com/mcp` and uses the Hub's OAuth sign-in.

From a checkout of the distribution source, validate and install the plugin at `plugins/attuant-os`:

```sh
agy plugin validate --strict ./plugins/attuant-os
agy plugin install ./plugins/attuant-os
```

For an extracted release archive, use the directory containing `plugin.json` instead. Open `/mcp` in Antigravity to check the connection and finish browser sign-in when prompted. Choose the company you intend to work in. Ask **“List the boards I can access in my current company”** to verify access. Your connected tools depend on the company, the granted OAuth scope, and your role in each product.

Depending on your granted OAuth scopes and native Hub permissions, tools can read records and also create, update, or delete items, send CRM emails and CX messages, enroll or cancel email sequences, approve or publish Content brand profile versions, delete unreferenced drafts, CRM meetings, or manual Finance records, and cancel eligible Finance sales. Sensitive write operations require a two-step preview (`dryRun`) and explicit confirmation (`confirmToken`) before execution.

[Connector setup](https://hub.attuant.com/integrations/mcp) · [Privacy policy](https://attuant.com/legal/privacy/) · [Terms of service](https://attuant.com/legal/terms/) · [Support](mailto:support@attuant.com)
