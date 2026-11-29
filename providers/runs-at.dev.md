```text
  __                         _         _                       _
 / _|                       | |       | |                     (_)
| |_ _ __ ___  ___ ___ _   _| |__   __| | ___  _ __ ___   __ _ _ _ __  ___
|  _| '__/ _ \/ _ \/ __| | | | '_ \ / _` |/ _ \| '_ ` _ \ / _` | | '_ \/ __|
| | | | |  __/  __/\__ \ |_| | |_) | (_| | (_) | | | | | | (_| | | | | \__ \
|_| |_|  \___|\___||___/\__,_|_.__/ \__,_|\___/|_| |_| |_|\__,_|_|_| |_|___/
```

# runs-at.dev

**Free subdomains with flexible DNS management and an open-source registry.**

[Website](https://runs-at.dev/) / [Dashboard](https://runs-at.dev/manage) / [GitHub](https://github.com/preetmendpara/runs-at.dev)

---

## Overview

runs-at.dev is an open-source subdomain provider designed for developers, personal websites, portfolios and independent projects. Users can register through a web interface or GitHub pull request and configure DNS records through a management dashboard.

| Feature | Details |
| :--- | :--- |
| **Provider** | runs-at.dev |
| **Example** | `project.runs-at.dev` |
| **Price** | Free |
| **Registration** | Website or GitHub pull request |
| **Approval** | Automated website registration |
| **Minimum length** | 2 characters |
| **Maximum length** | 32 characters |
| **Account required** | GitHub |
| **Domain limit** | 1 per eligible account |
| **DNS delegation** | Not supported |
| **HTTPS** | Supported through compatible hosting |
| **Commercial use** | Permitted under provider policy |
| **Renewal requirements** | No scheduled renewal |
| **Source code license** | AGPL-3.0 |

## Available extensions

| Extension | Price |
| :--- | :--- |
| `.runs-at.dev` | Free |

Additional registration slots may be granted by the administrator.

## DNS support

| Record | Availability |
| :--- | :--- |
| `A` | Supported |
| `AAAA` | Supported |
| `CNAME` | Supported |
| `MX` | Supported |
| `TXT` | Supported |
| `CAA` | Not supported |
| `SRV` | Not supported |
| `NS` | Not supported |
| `URL` | Supported through HTTP redirects |

Users can also configure up to 10 nested DNS labels beneath their registered subdomain.

A CNAME record cannot coexist with other record types at the same hostname.

## Registration

1. Visit [runs-at.dev](https://runs-at.dev/).
2. Search for your desired subdomain.
3. Sign in using your GitHub account.
4. Claim your available subdomain.
5. Open the [management dashboard](https://runs-at.dev/manage).
6. Configure your preferred DNS records.
7. Connect the subdomain to your hosting provider.

Alternatively, users can register by submitting a pull request to the official GitHub repository.

## Requirements

- A GitHub account at least 30 days old.
- At least one public GitHub repository.
- An available registration slot.
- A valid subdomain containing 2 to 32 characters.
- Compliance with the provider's usage policies.

## Supported hosting platforms

- GitHub Pages
- Vercel
- Netlify
- Cloudflare Pages

Other hosting providers may be compatible through supported DNS records.

## Additional features

- Automatically generated GitHub profile page.
- HTTP redirects.
- DNS configuration dashboard.
- Public registration history.
- Live configuration diagnostics.
- Email routing through external mail providers.
- Open-source registration infrastructure.

## Advantages and limitations

| Advantages | Limitations |
| :--- | :--- |
| Completely free registration | One registration slot by default |
| Web-based DNS management | GitHub account required |
| Commercial usage permitted | Account eligibility requirements |
| Multiple supported DNS records | No nameserver delegation |
| Nested subdomains supported | No guaranteed uptime |
| Built-in profile pages | Inactive names may be reclaimed |
| Open-source infrastructure | Registration records are public |
| No renewal fees | Subdomains cannot be transferred to a registrar |

## Resources

- [Official website](https://runs-at.dev/)
- [Management dashboard](https://runs-at.dev/manage)
- [Registration repository](https://github.com/preetmendpara/runs-at.dev)
- [DNS record reference](https://runs-at.dev/docs/records)
- [GitHub Pages guide](https://runs-at.dev/docs/guides/github-pages)
- [Vercel guide](https://runs-at.dev/docs/guides/vercel)
- [Frequently asked questions](https://runs-at.dev/faq)
- [Usage policy](https://runs-at.dev/policy)
- [Privacy policy](https://runs-at.dev/privacy)
- [Contact](https://runs-at.dev/contact)
- [Report abuse](mailto:abuse@runs-at.dev)

---

<sub>Last reviewed: November 29, 2026. Information is based on publicly available documentation. Registration and DNS functionality have not been independently tested.</sub>

[Return to directory](../README.md)
