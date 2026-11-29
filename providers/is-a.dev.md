```text
  __                         _         _                       _
 / _|                       | |       | |                     (_)
| |_ _ __ ___  ___ ___ _   _| |__   __| | ___  _ __ ___   __ _ _ _ __  ___
|  _| '__/ _ \/ _ \/ __| | | | '_ \ / _` |/ _ \| '_ ` _ \ / _` | | '_ \/ __|
| | | | |  __/  __/\__ \ |_| | |_) | (_| | (_) | | | | | | (_| | | | | \__ \
|_| |_|  \___|\___||___/\__,_|_.__/ \__,_|\___/|_| |_| |_|\__,_|_|_| |_|___/
```

# is-a.dev

**Free subdomains for developers, portfolios and open-source projects.**

[Website](https://is-a.dev/) / [Register](https://github.com/is-a-dev/register) / [Documentation](https://docs.is-a.dev/)

---

## Overview

is-a.dev is a community-maintained service offering free subdomains to software developers. Registrations and DNS modifications are handled through GitHub pull requests, with DNS infrastructure supported by Cloudflare's Project Alexandria program.

| Feature | Details |
| :--- | :--- |
| **Provider** | is-a.dev |
| **Example** | `project.is-a.dev` |
| **Price** | Free |
| **Registration** | GitHub pull request |
| **Approval** | Manual |
| **Minimum length** | 1 character |
| **Maximum length** | 63 characters per label |
| **Account required** | GitHub |
| **Minimum age** | 13 years |
| **DNS delegation** | Restricted |
| **HTTPS** | Supported |
| **Commercial use** | Prohibited |
| **Renewal requirements** | Not clearly documented |

## Available extensions

| Extension | Price |
| :--- | :--- |
| `.is-a.dev` | Free |

The team also operates a separate service offering `.is-a.bot` subdomains through [is-a.bot](https://is-a.bot/).

## DNS support

| Record | Availability |
| :--- | :--- |
| `A` | Supported |
| `AAAA` | Supported |
| `CNAME` | Supported |
| `MX` | Supported |
| `TXT` | Supported |
| `CAA` | Supported |
| `SRV` | Supported |
| `TLSA` | Supported |
| `DS` | Requires NS records |
| `NS` | Restricted |
| `URL` | Supported through redirects |

Nameserver delegation is reviewed individually and requires a valid technical justification. Users must have owned an is-a.dev subdomain for at least 30 days before requesting delegation.

## Registration

1. Visit [is-a.dev](https://is-a.dev/).
2. Check whether your desired subdomain is available.
3. Fork the [registration repository](https://github.com/is-a-dev/register).
4. Create a JSON file inside the `domains` directory.
5. Configure your DNS records according to the documentation.
6. Submit a pull request containing your registration.
7. Wait for a maintainer to review and merge your request.
8. Connect the subdomain to your hosting provider.

Read the official [quickstart guide](https://docs.is-a.dev/quickstart/) before submitting your registration.

## Supported hosting platforms

- GitHub Pages
- Cloudflare Pages
- Vercel
- Netlify
- Render
- Railway
- Replit
- Firebase Hosting
- Codeberg Pages

Other hosting providers may also be compatible.

## Advantages and limitations

| Advantages | Limitations |
| :--- | :--- |
| Completely free registration | Manual approval required |
| Developer-focused extension | Commercial use prohibited |
| Extensive DNS record support | Restricted nameserver delegation |
| Open-source registration system | GitHub account required |
| Cloudflare DNS infrastructure | Approval times vary |
| Nested subdomains supported | Existing website required |
| Short subdomains permitted | One single-letter subdomain per user |

Registration requests should be submitted manually. The maintainers discourage AI-generated pull requests and may reject them.

## Resources

- [Official website](https://is-a.dev/)
- [Registration repository](https://github.com/is-a-dev/register)
- [Documentation](https://docs.is-a.dev/)
- [Quickstart guide](https://docs.is-a.dev/quickstart/)
- [Domain structure](https://docs.is-a.dev/domain-structure/)
- [Frequently asked questions](https://docs.is-a.dev/faq/)
- [Terms of service](https://github.com/is-a-dev/register/blob/main/TERMS_OF_SERVICE.md)
- [Report abuse](https://github.com/is-a-dev/register/issues)
- [Contact](mailto:admin@is-a.dev)

---

<sub>Last reviewed: November 29, 2026. Information is based on publicly available documentation. Registration and DNS functionality have not been independently tested.</sub>

[Return to directory](../README.md)
