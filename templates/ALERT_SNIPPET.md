# The Alarm (starter version)

## How it works, in plain words

A tiny piece of code on your page asks one question every time the page loads: **am I at home?**

It holds a short list of your own domains. If the page is running on one of them, it does nothing at all.

If the page is running somewhere else, it sends a small signal to an address that belongs to you. The signal carries the name of the domain the page is on. Your automation tool catches the signal and emails you.

So when someone clones your page and puts it on their domain, the copy reports itself.

*For the technical: a hostname check against an allow list. On a miss, the page requests a webhook URL with the hostname and path as parameters. The webhook triggers an email.*

## Part 1: your alert address

You need one address that emails you when a signal arrives. Any automation tool can do this: n8n, Zapier, Make.

1. Make a new automation.
2. First step: a **webhook**. Plain words: a web address that catches a signal.
3. Second step: **send me an email**. Subject: `Site copy alert`. Body: whatever details came in.
4. Turn it on. Copy the webhook address.

Keep that address private. Don't post it. In the code below it's shown as the placeholder `https://YOUR-ALERT-URL`.

Ask your AI for help:

```
I use [n8n / Zapier / Make]. Walk me through making a simple automation, step by step: it starts with a webhook (a web address that catches a signal), and when a signal arrives it emails me the subject "Site copy alert" with whatever details came in. Tell me where to copy the webhook address when it's ready.
```

## Part 2: the code

Paste this into your site's custom code, at the end of the page, on every page you care about.

Change 2 things:

1. `yourdomain.com` to your real domain (keep the `www` line too).
2. `https://YOUR-ALERT-URL` to your alert address.

```html
<script>
(function () {
  // Domains where this page is allowed to live. Add your own.
  var home = ["yourdomain.com", "www.yourdomain.com"];
  var here = location.hostname;
  if (home.indexOf(here) < 0 && here.indexOf("localhost") < 0) {
    // Not at home. Send the alert with the domain and page it's on.
    new Image().src = "https://YOUR-ALERT-URL" +
      "?copied_on=" + encodeURIComponent(here) +
      "&page=" + encodeURIComponent(location.pathname);
  }
})();
</script>
```

What it sends: the domain the page is on, and the page path. Nothing else. On your own domain it stays silent.

## Part 3: test it

1. Open your site builder's **preview link**. A preview link isn't on your home list, so the alarm should fire.
2. Check your email for `Site copy alert`. It should name the preview domain.
3. When it works, add the preview domain to the `home` list so your own previews stop alerting.

If your builder's preview doesn't run custom code, publish the code on one test page and open that page through any address that isn't on your home list.

## What to expect

- You may get an alert from a translation or cache service that shows your page under its own address. That's not a copy. Add that domain to your home list if it keeps coming.
- One copy can send many alerts, one per visit. In your automation tool, you can add a step that only emails you the first time it sees a new domain. Ask your AI how.
- A careful copier can remove the code. That's why you also have the fingerprint comment, the fingerprint sentence and your dated proof.

## When an alert is real

Go to `PROOF_CHECKLIST.md` first. Then `TAKEDOWN_REQUEST.md`.
