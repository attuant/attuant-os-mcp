# Attuant OS for Gemini CLI

Install the extension from the public distribution repository.

```sh
gemini extensions install https://github.com/attuant/attuant-os-mcp
```

For an extracted release archive, use the directory containing `gemini-extension.json` instead. In a Gemini CLI session, use `/mcp auth attuant-os` and complete Hub sign-in and company selection in the browser. Run `/mcp` to inspect the connection, then ask Gemini to list the boards you can access. Gemini discovers OAuth from the Hub server over Streamable HTTP. The browser must be able to return to the Gemini CLI's local callback.

Depending on your granted OAuth scopes and native Hub permissions, tools can read records and also create, update, or delete items, send CRM emails and CX messages, enroll or cancel email sequences, approve or publish Content brand profile versions, delete unreferenced drafts, CRM meetings, or manual Finance records, and cancel eligible Finance sales. Sensitive write operations require a two-step preview (`dryRun`) and explicit confirmation (`confirmToken`) before execution.

[Attuant Hub connector setup](https://hub.attuant.com/integrations/mcp) · [Google Gemini CLI MCP setup](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html) · [Attuant Hub privacy policy](https://attuant.com/legal/privacy/) · [Terms of service](https://attuant.com/legal/terms/)

For Google Antigravity, see the [Attuant OS plugin setup](plugins/attuant-os/README.md).
