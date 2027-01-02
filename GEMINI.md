# Overturo

Overturo is the trust conductor: it records the decisions between people, organisations and their data, and gives each one a signed record. This extension connects Gemini CLI to a person's Overturo account through their own secure sign-in and adds thirteen skills, one per task: check consent before an outreach, request an approval before an irreversible action, look up and verify a record, review an agent's authority, prepare compliance evidence, integrate Overturo into an application, see where an account stands, see how a flow is doing, prepare a consent form from a template, change a live setting, answer a data rights request, check a privacy policy against the live flows, and fill an impact assessment from a flow. The assistant sees only what the person's permissions allow, and by default withdrawing a consent, objecting, revoking a grant or a delegation, and answering, filing or cancelling a data rights request wait for the person's decision; a change to a live setting always does.

## Your host

An Overturo account is on one host, and the connector is that host's gateway. This extension points at overturo.com. If you sign in to another host, add a server named `overturo` to your own Gemini CLI settings with your host's gateway URL and sign-in endpoints; a server of the same name in your settings takes precedence over the extension's.

- overturo.com: `https://overturo.com/mcp/v1/agent` (sign-in at `https://auth.overturo.com`)
- overturo.co.uk: `https://overturo.co.uk/mcp/v1/agent` (sign-in at `https://auth.overturo.co.uk`)
- overturo.eu: `https://overturo.eu/mcp/v1/agent` (sign-in at `https://auth.overturo.eu`)
- overturo.ch: `https://overturo.ch/mcp/v1/agent` (sign-in at `https://auth.overturo.ch`)

Documentation: https://overturo.com/developers/mcp
