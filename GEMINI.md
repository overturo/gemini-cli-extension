# Overturo

Overturo is the trust conductor: it records the decisions between people, organisations and their data, and gives each one a signed record. This extension connects Gemini CLI to a person's Overturo account through their own secure sign-in and adds nine skills, one per task: check consent before an outreach, request an approval before an irreversible action, look up and verify a record, review an agent's authority, prepare compliance evidence, integrate Overturo into an application, answer a data rights request, check a privacy policy against the live flows, and fill an impact assessment from a flow. The assistant sees only what the person's permissions allow, and by default withdrawing a consent, objecting, revoking a grant or a delegation, and answering, filing or cancelling a data rights request wait for the person's decision.

## Your host

An Overturo account lives on one host, and the connector is that host's gateway. This extension points at the United States host. If your account lives elsewhere, add a server named `overturo` to your own Gemini CLI settings with your host's gateway URL and sign-in endpoints; a server of the same name in your settings takes precedence over the extension's.

- United States: `https://overturo.com/mcp/v1/agent` (sign-in at `https://auth.overturo.com`)
- United Kingdom: `https://overturo.co.uk/mcp/v1/agent` (sign-in at `https://auth.overturo.co.uk`)
- European Union: `https://overturo.eu/mcp/v1/agent` (sign-in at `https://auth.overturo.eu`)
- Switzerland: `https://overturo.ch/mcp/v1/agent` (sign-in at `https://auth.overturo.ch`)

Documentation: https://overturo.com/developers/mcp
