# RansomLeak Tines templates

Turn a security event into a RansomLeak training assignment from any [Tines](https://www.tines.com) story. When someone trips a detection (a reported phish, a DLP hit, a leaked credential, a cloud misconfig), assign them the matching RansomLeak module automatically and get back a signed deep link they follow to finish it.

These are ready-to-import Tines stories. No custom code, and no RansomLeak-side setup beyond an API key.

## What's included

| File | Purpose |
|------|---------|
| `stories/ransomleak-assign-training.story.json` | The reusable **"RansomLeak: Assign Training"** sub-story. Build the auth and the API call once, then call it from any detection story. |
| `stories/example-phishing.story.json` | Reported or detected phish, assign phishing training |
| `stories/example-insider-risk.story.json` | DLP / data-handling violation, assign data-handling training |
| `stories/example-password-compromise.story.json` | Breached or reused credential, assign MFA / password-hygiene training |
| `stories/example-cloud-misconfig.story.json` | Cloud or IaC misconfig, assign secure-configuration training |

The four examples all call the same sub-story with a different `exercise_slug` and trigger type.

## Prerequisites

- A RansomLeak tenant. Your host looks like `https://<your-subdomain>.ransomleak.com`.
- A RansomLeak API key with the **Integration** scope. Create one in **Settings &rarr; API** in your RansomLeak admin and tick **Integration API**.

## One-time setup in Tines

1. Create a **Global Resource** named `ransomleak_host` (type: text) set to your host, for example `https://acme.ransomleak.com`.
2. Create a **Credential** named `ransomleak_api_key` (type: text, secret) set to your Integration API key. For defense in depth, restrict it to your host under "URLs and Domains".
3. **Import** `stories/ransomleak-assign-training.story.json` (Stories &rarr; Import, or the Stories Import API).

## Use it

From any detection story, add a **Send to Story** action targeting **"RansomLeak: Assign Training"** and pass:

```json
{
  "exercise_slug": "double-barrel-phishing",
  "email": "{{ .your_alert.user_email }}",
  "idempotency_key": "phishing-{{ .your_alert.id }}",
  "trigger_type": "phishing",
  "story_name": "Phishing IR",
  "callback_url": ""
}
```

The four `example-*.story.json` files are starting points you can import and adapt. After importing an example, re-select the sub-story in its **Send to Story** action (Tines resolves the reference through the picker, not by name).

The sub-story returns:

```json
{ "assignment_id": "…", "status": "pending", "deep_link": "https://<your-host>/exercise/<slug>?token=…" }
```

## Use real exercise slugs

The `exercise_slug` values in the examples are illustrative. Pull the real slugs for your tenant from `GET {ransomleak_host}/api/integration/exercises` and replace them. A slug that does not exist returns `404 Exercise not found`.

## Optional: completion writeback

Pass a Tines webhook URL as `callback_url` and RansomLeak POSTs it when the user finishes the exercise, so you can post a Slack note, update a case, or close the loop. Leave it empty if you do not need it.

## How it works

Each assignment is one authenticated call:

```
POST {ransomleak_host}/api/integration/assignments
Authorization: Bearer <your Integration API key>
Content-Type: application/json

{
  "exerciseSlug": "double-barrel-phishing",
  "user": { "email": "jane@acme.com" },
  "idempotencyKey": "phishing-12345",
  "triggerContext": { "source": "tines", "triggerType": "phishing", "storyName": "Phishing IR" }
}
```

`idempotencyKey` makes it safe to retry: repeating the same key returns the original assignment instead of creating a duplicate.

## Links

- RansomLeak: https://ransomleak.com
- Integrations overview: https://ransomleak.com/integrations/

## License

MIT. See [LICENSE](LICENSE).
