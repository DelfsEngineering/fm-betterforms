# Common Hooks

Common hooks are **server calls** that are available across the application, rather than being tied to a single page.

For FileMaker developers, this is the key distinction:

* **Hooks** are server-side calls into your FileMaker scripts.
* **Actions** and **named actions** are client-side workflows.
* A named action can include a `runUtilityHook` action when a workflow needs to call a server hook.

Use **Common Hooks** for app-wide authentication, registration, notification, and API-entry logic. Use [Scoped Hooks](hooks.md) for page-specific server logic such as `onUtility`.

## Common Hook Set Name

`commonHookSetName` is part of how BetterForms routes common hook calls from the web application into the correct FileMaker script set.

* Keep the name short and app-oriented, for example `portal`, `admin`, or `cart`.
* This belongs mainly to setup and architecture, so this page only mentions it briefly.
* The important practical point is that multiple BetterForms front ends can point at the same back end while still using different common hook handlers.

This older flowchart is still useful if you want a high-level picture of how a hook request moves from the browser through BetterForms and into your FileMaker hook scripts:

<figure><img src="../../.gitbook/assets/productionflo-system (4).png" alt="Hook flowchart showing browser, BetterForms, and FileMaker hook routing"><figcaption></figcaption></figure>

## Common Hooks At A Glance

| Hook                   | Purpose                                                     | Typical Trigger                        |
| ---------------------- | ----------------------------------------------------------- | -------------------------------------- |
| `onLogin`              | Post-login server-side business logic                       | Successful authentication              |
| `onRegistration`       | Post-registration server-side business logic                | Successful `authRegister`              |
| `onAuthNotifier`       | Sends verification, reset, and magic-link notifications     | Auth email / notification flows        |
| `onBeforeRegistration` | Allows or blocks registration before the user is created | Password signup (`authRegister`) and OAuth new-user creation |
| `onApiCall`            | Handles `/api*` and, from 3.5.69 (beta), optional `/.well-known/*` files | Requests to `/api*` and rewritten well-known GETs |
| `onSiteMap`            | Adds dynamic clean URLs to the generated sitemap            | Requests to `/sitemap.xml`             |

## onLogin

`onLogin` runs after a user has authenticated successfully.

This is a **server hook**, not a client action. Use it when you want FileMaker-side logic to run after login, for example:

* loading app-level flags or user-related data
* returning actions based on roles or business rules
* overriding the post-login destination

### Redirect Behavior

BetterForms does **not** require you to always return a `path` action from `onLogin`.

The current redirect order is:

1. If `onLogin` returns a `path` action, that takes priority.
2. Otherwise, if the login URL included a `redirect` query parameter, BetterForms navigates there.
3. Otherwise, BetterForms falls back to `/`.

That means you should only return a `path` action when you intentionally want to override the normal post-login destination.

### Relationship To Client `onLogin`

BetterForms can also run a client-side named action called `onLogin`.

Keep the distinction clear:

* `onLogin` on this page is the **server hook** called through FileMaker
* `site.content.namedActions.onLogin` is a **browser-side named action**

In the real login flow, both can be involved. Treat them as separate workflow layers rather than relying on a strict "one always runs before the other" mental model.

Use the server hook for FileMaker business logic and returned actions. Use the client named action for browser-side UI or state work.

### What You Can Return

`onLogin` can return actions just like other server hooks. Those actions are inserted back into the active action thread and executed in the client.

In practice, this means:

* FileMaker decides the business logic
* BetterForms runs any returned actions in the browser
* a returned `path` action changes where the user goes next

## onRegistration

`onRegistration` runs after `authRegister` successfully creates a user. It runs on the server as part of that same sign-up request, before the browser continues.

The payload includes:

* `data.user` — the user record that was just created. `id` and `recid` are that row. A user identity sent from the browser is not used.
* `data.model` — the sign-up page model, without `password` or `password2`
* `data.form` and `data.pages` — the sign-up page schema. `form.hookSetName` is not included.
* `data.query` — the query string from the sign-up URL

The helper script `SubService onRegistration` looks up `ui_Users` by `data.user.id` (or by `data.user.recordId` when `id` is empty) and replaces `data.user` with `ui_Users::asJSON` before your hook script runs. Your script sees the user row from the helper file, including `recid`.

Use it for server-side logic such as:

* creating related records
* setting default values
* storing app-specific user metadata
* returning follow-up actions

Actions returned by the hook are inserted into the sign-up action thread. If the hook returns no actions, the browser continues and goes to `/dash`. If the hook returns an error, the user record still exists and the action thread stops.

The sign-up request waits for this hook. A long script delays the response. The browser allows 30 seconds for the whole request.

## onAuthNotifier

`onAuthNotifier` is the common hook used for authentication-related notifications.

This is typically where FileMaker sends:

* verification emails
* password-reset emails
* magic-link emails
* optional follow-up notifications after certain auth events

The hook receives:

* `type` — the auth event, such as `resendVerifySignup`, `sendResetPwd`, or `sendMagicLogin`
* `user` — the user record for that event
* `state.host` and `state.subdomain` — so FileMaker can build the correct link

The verification email sent during `authRegister` (`type` `resendVerifySignup`) also includes `data.model`, the sign-up page model. A later verification resend, a password reset, and a magic-link email do not include `data.model`.

If your app uses registration, password reset, or magic-link login, this hook is one of the most important common hooks to configure correctly.

If you are upgrading an older V2 helper-file implementation, make sure your FileMaker notifier script also handles the newer `sendMagicLogin` type used by magic-link sign-in requests. See the compatibility note here:

* [Backward Compatibility for V2 to V3](../../cookbook-coming-soon/backward-compatibility-v2-to-v3.md)

## onBeforeRegistration

`onBeforeRegistration` runs **before** a new user record is created. Use it when FileMaker should decide who is allowed to sign up.

It is called for both registration paths (Klai Studio `3.5.x` and later for password signup):

* email/password registration via `authRegister`
* OAuth when the provider user does not already exist

### OAuth registration names

For a new OAuth user in base code 3.5.125 and later, read `email`, `nameFirst`, and
`nameLast` from `$$BF_User` to populate your application's Person/profile record.
These are registration inputs before the Helper login exists; names can be empty.
See [Names on a New OAuth Signup](../authentication/oauth.md#names-on-a-new-oauth-signup)
for provider mapping, Google profile retrieval, and testing. Returning sign-ins do
not run this hook or refresh stored names.

### What To Return

Set `model.createUser` in your FileMaker script result:

| `model.createUser` | Meaning |
| --- | --- |
| `true` | Allow this registration |
| `false` | Block this registration |

If password signup is blocked, the Klai Sign Up page shows this error after **Create Account**:

`User not authorized to register.`

That message appears when the hook sets `model.createUser` to `false`. If the hook is missing, signup still continues.

Typical uses:

* allow only approved email domains
* require an invite or matching FileMaker record before signup
* inspect query parameters passed into the registration or OAuth start URL

### Password signup and new OAuth users

Set `createUser` to `false` to stop a new account. If the hook is missing, the account is still created. This is the same for password signup and for a new OAuth user.

| Flow | `createUser` false | Hook missing |
| --- | --- | --- |
| Password signup | Blocked | Account is still created |
| New OAuth user | Blocked | Account is still created |

An existing person who already has a password is not created again. They are asked to sign in with that password once so the provider login can be connected. See [OAuth](../authentication/oauth.md).

Blocking registration is separate from **Auto Enable User Accounts** in the helper file. Auto Enable controls whether a newly created user can sign in (`isEnabled`). This hook controls whether the user is created at all.

## onApiCall

`onApiCall` is the common hook behind the BetterForms universal API callback endpoint.

Use it when you want FileMaker to respond to inbound API requests at `/api*`.

From Klai Studio / BetterForms **3.5.69** (beta), `GET`/`HEAD` `/.well-known/*` (except MCP discovery and ACME) is also dispatched through this hook. That is only needed for cases such as Apple Pay domain association files. See [Well-Known URLs (beta)](well-known.md).

This hook is documented in more detail here:

* [API Callback Endpoint](callback.md)
* [Well-Known URLs (beta)](well-known.md)

## onSiteMap

`onSiteMap` is the common hook BetterForms uses when generating `/sitemap.xml`.

Use it when your public SSR pages include dynamic clean URLs such as:

* `/products/PRD_123`
* `/blog/how-to-code`
* `/articles/widget-pro`

BetterForms already includes static SSR-enabled layouts in the sitemap automatically. `onSiteMap` is for adding the dynamic URLs that cannot be listed directly from static layout keys.

### What It Should Return

Return your dynamic sitemap URLs in `response.urls`:

```json
{
  "response": {
    "urls": [
      { "loc": "/products/PRD_D3758281-4BE9-4DAC-9E74-3ED4DAE718C2" },
      { "loc": "/products/PRD_7D0CD18C-876A-4CBD-B157-C8E638FD4E7D", "lastmod": "2026-04-11" }
    ]
  }
}
```

### Rules

* `loc` is required
* `loc` must start with `/`
* return clean URLs, not hash URLs
* `lastmod` is optional

If the hook is missing, BetterForms still returns a valid static-only sitemap. If the hook returns malformed data, BetterForms ignores the bad dynamic payload and falls back to the static sitemap.

## Related Pages

* [Scoped Hooks](hooks.md)
* [Lifecycle Hooks](lifecycle-hooks.md)
* [Authentication](../authentication/)
* [User Registration & Verification](../authentication/user-registration.md)
* [OAuth](../authentication/oauth.md)
* [Authentication Actions](../actions-processor/authentication-actions.md)
* [API Callback Endpoint](callback.md)
* [Well-Known URLs (beta)](well-known.md)
* [Keeping Keys Private](payloadobject.md)
* [Reducing Payload Size](env_vars.md)
