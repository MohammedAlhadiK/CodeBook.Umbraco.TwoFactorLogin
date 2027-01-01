# Two-factor login for the Umbraco backoffice

Adds two-factor login (2FA) to the Umbraco backoffice. After their password, people type a code from an app on their phone,
such as Microsoft Authenticator or Google Authenticator. A stolen password alone is then not enough to sign in.

You install the package and it works, without writing code. The setup screen is in English and Arabic.

![The setup screen in English and Arabic](screenshots/01-setup.png)

Built and tested on Umbraco 19. It is for backoffice users, not for members of the website.

The package is commercial: free on localhost, and with a licence key on other domains.

## Demo video

It plays here without sound. To hear the voice that explains each step, [download the MP4](https://github.com/code-book-dev/CodeBook.Umbraco.TwoFactorLogin/raw/main/video/demo.mp4) (1:25).

![Demo video of the two-factor login](video/demo.webp)

## Set up

**1. Install the package** and restart the site.

```bash
dotnet add package CodeBook.Umbraco.TwoFactorLogin
```

**2. Everyone turns it on for themselves:** click your avatar at the top right, choose "Configure Two-Factor", then
"Enable", and follow the three steps on the screen.

The next time they sign in, Umbraco asks for the code after the password. To turn it off again, they use the same menu and
need a code from the app.

You can also require it for everyone, see below.

![Umbraco asks for the code after the password](screenshots/02-code.png)

## Require it for everyone

By default, two-factor login is a choice per person. To make everyone use it, set `Required` in `appsettings.json` and
restart the site:

```json
{
  "TwoFactorLogin": {
    "Required": true
  }
}
```

People who have not set up their app then see the setup screen right after their password. They are only signed in once a
code from their app is right. This is checked on the server, so they cannot get around it.

<img src="screenshots/03-required.png" alt="The setup screen after the password" width="420">

- **It applies from the next sign-in on.** People who are signed in already can go on until then.
- **Whoever signs in first with the password sets up the phone.** Ask people to sign in soon after you turn it on, and
  disable the accounts that nobody uses.
- **To move to a new phone,** people turn it off in their profile with a code from the old one, and set up the new one at
  their next sign-in.
- **On domains other than localhost it needs a valid licence key**, because people could not set up their app without one.
  With no key or an expired one, only people who have set up their app are asked for a code, and the log has a warning. With
  a valid key, people who have not set it up cannot sign in on domains that the key does not cover.
- If you use Umbraco's basic authentication with its own login page, people must first sign in once at `/umbraco`, because
  that page cannot show the setup screen.

## Good to know before you start

- **To see whether it is on for someone,** an administrator opens the user in the Users section, then the "..." menu at the
  top right, then "Configure 2FA".
- **Someone lost their phone:** an administrator chooses "Disable" in that same place. The person can then sign in with
  only the password, and set up the new phone. If you require two-factor login, they do so while signing in.
- **Have at least two administrators**, because you cannot disable it for yourself without a code. If the only
  administrator loses their phone, set `"Enabled": false` (see below) and restart the site. Sign in with the password and
  add a second administrator. Then set `Enabled` back to `true`, restart, and let the second one disable it for the first.
- **Sign-ins with Google, Microsoft Entra ID and the like** do not need the code, because those services have their own
  second step. To ask for the code there too, set `Umbraco:CMS:Security:UserBypassTwoFactorForExternalLogins` to `false`.
- **Every code works once.** After signing in, wait for the next code before you use one again. With several servers, each
  server keeps its own list of used codes.
- **Wrong codes count as wrong passwords:** after five of them, Umbraco locks the user. An administrator can unlock them.
- **If a right code is refused,** the clock of the phone or the server is off by more than half a minute. Set it to
  automatic.
- If you followed Umbraco's own tutorial for two-factor login before, remove that code first. Umbraco does not start with
  both. People who set up their app with it can keep using it.

## Pricing

| Licence | Price | Covers |
|---|---|---|
| Single site | **$149 per year** | One production domain and all its subdomains, including staging |
| Agency | **$499 per year** | Up to 10 client sites |

**Launch offer:** the first 10 customers pay **$99** for the first year of a single-site licence.

Prices are in US dollars. Localhost is always free, so you can try everything before you buy. A licence includes the
updates released during the year. If you don't renew it, people who use two-factor login keep using it, but nobody else can
set it up.

To buy, or to ask about an invoice, a purchase order or more sites, use the [Code Book contact form](https://code-book.codebook.workers.dev/en/#contact).

## Licence key

**On localhost everything works without a key**, so you can try it and develop with it freely. On any other domain, people
need a licence key on the site to set up their app.

Licences are yearly, per website: see the [current prices](#pricing).

**To buy a licence**, use the [Code Book contact form](https://code-book.codebook.workers.dev/en/#contact)
with the domains you want to use it on. You receive a key by email. Add it to `appsettings.json`, or to the environment
variable `TwoFactorLogin__LicenceKey`, and restart the site:

```json
{
  "TwoFactorLogin": {
    "LicenceKey": "TFAL1...."
  }
}
```

A key for `example.com` also covers `www.example.com`. A key for `*.example.com` covers `example.com` and all its
subdomains, which is useful for staging sites.

The log shows the licence when the site starts, for example `Two-factor login: licensed to <your company> for example.com`.

**When a licence ends, nobody loses protection and nobody is locked out.** People who use two-factor login are still asked
for their code, and can turn it off. Only setting it up, and requiring it, need a valid licence.

The key is checked on your own server; the package never contacts us. The check uses the host name that the site receives.
If a proxy changes the host name, forward the original one with
[forwarded headers](https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer).

## Settings

All settings are in the `TwoFactorLogin` section, and all are optional. Every change needs a restart.

| Setting | Default | Meaning |
| --- | --- | --- |
| `Enabled` | `true` | `false` turns two-factor login off **for everyone**: a password is then enough. The setups are kept. |
| `Required` | `false` | `true` makes everyone set up two-factor login before they can sign in. |
| `SiteName` | the domain | The name that people see in their app. |
| `LicenceKey` | | The key you bought. Not needed on localhost. |

If you remove the package, a password is enough again too.

## Help and licence terms

Please open an issue at
[github.com/code-book-dev/CodeBook.Umbraco.TwoFactorLogin/issues](https://github.com/code-book-dev/CodeBook.Umbraco.TwoFactorLogin/issues).

This is commercial software: a paid licence is required to use it on any domain other than localhost. See the
[licence terms](https://github.com/code-book-dev/CodeBook.Umbraco.TwoFactorLogin/blob/main/LICENSE).

This package is made by Code Book. It is not a product of Umbraco, Google or Microsoft.
