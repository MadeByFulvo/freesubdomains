```text
  __                         _         _                       _
 / _|                       | |       | |                     (_)
| |_ _ __ ___  ___ ___ _   _| |__   __| | ___  _ __ ___   __ _ _ _ __  ___
|  _| '__/ _ \/ _ \/ __| | | | '_ \ / _` |/ _ \| '_ ` _ \ / _` | | '_ \/ __|
| | | | |  __/  __/\__ \ |_| | |_) | (_| | (_) | | | | | (_| | | | | \__ \
|_| |_|  \___|\___||___/\__,_|_.__/ \__,_|\___/|_| |_| |_|\__,_|_|_| |_|___/
```

# is-a-good.dev

**Free subdomains for developers, personal websites and portfolios.**

[Website](https://is-a-good.dev/) / [Register](https://github.com/is-a-good-dev/register) / [Documentation](https://docs.is-a-good.dev/)

---

## Overview

is-a-good.dev is a community-maintained subdomain provider offering free addresses to developers worldwide. The service operates through an open-source registration system and uses Cloudflare for its DNS infrastructure.

| Feature | Details |
| :--- | :--- |
| **Provider** | is-a-good.dev |
| **Example** | `project.is-a-good.dev` |
| **Price** | Free |
| **Registration** | GitHub pull request or CLI |
| **Approval** | Manual |
| **Approval time** | Variable |
| **Account required** | GitHub |
| **Domain limit** | 1 per user |
| **DNS delegation** | Not officially confirmed |
| **HTTPS** | Supported through compatible hosting |
| **Commercial use** | Prohibited |
| **Infrastructure** | Cloudflare |
| **Renewal requirements** | Subdomains must remain active |
| **Source code license** | GPL-3.0 |

## Available extensions

| Extension | Price |
| :--- | :--- |
| `.is-a-good.dev` | Free |

Registrations are intended for personal websites, blogs and developer portfolios.

## DNS support

| Record | Availability |
| :--- | :--- |
| `A` | Supported |
| `AAAA` | Implemented in source code |
| `CNAME` | Supported |
| `MX` | Not supported |
| `TXT` | Documented in JSON template |
| `NS` | Implemented in source code |
| `CAA` | Not documented |
| `SRV` | Not documented |
| `URL` | Requires an external redirect service |

The official documentation explicitly confirms A and CNAME support. Additional record types appear in the DNS configuration source code, but their availability for ordinary registrations should be confirmed with maintainers.

## Registration

1. Visit [is-a-good.dev](https://is-a-good.dev/).
2. Choose an available subdomain.
3. Fork the [registration repository](https://github.com/is-a-good-dev/register).
4. Create a JSON file inside the `domains` directory.
5. Provide your GitHub username, email address and DNS configuration.
6. Submit a pull request.
7. Address any changes requested by maintainers.
8. Wait for your registration to be approved and merged.

Read the official [format documentation](https://docs.is-a-good.dev/format.html) before submitting your registration.

## Command-line registration

The provider maintains an official command-line interface for registering subdomains.

Install the CLI:

```bash
npm install -g @is-a-good-dev/cli
```

Display available commands:

```bash
is-a-good-dev help
```

The shorter `iagd` command can also be used.

## Requirements

- A GitHub account.
- A valid contact email address.
- An available subdomain.
- A personal website, blog or portfolio.
- Valid DNS configuration.
- Compliance with the provider's registration policies.

## Supported hosting platforms

- GitHub Pages
- Replit
- Vercel, subject to verification requirements
- Other hosting providers supporting compatible DNS records

Netlify is currently listed as unsupported in the registration repository due to subdomain verification issues.

## Advantages and limitations

| Advantages | Limitations |
| :--- | :--- |
| Completely free registration | One subdomain per user |
| Open-source registration system | Manual approval required |
| Official command-line interface | GitHub account required |
| Cloudflare DNS infrastructure | Commercial usage prohibited |
| Configurable DNS records | Public projects are restricted |
| Suitable for developer portfolios | Email hosting not supported |
| Community-maintained service | Inactive subdomains may be removed |

Contact information submitted through the public registration repository may be publicly visible.

## Resources

- [Official website](https://is-a-good.dev/)
- [Registration repository](https://github.com/is-a-good-dev/register)
- [Documentation](https://docs.is-a-good.dev/)
- [JSON format reference](https://docs.is-a-good.dev/format.html)
- [Provider information](https://docs.is-a-good.dev/about.html)
- [DNS configuration source](https://github.com/is-a-good-dev/register/blob/main/dnsconfig.js)
- [Command-line interface](https://github.com/is-a-good-dev/cli)
- [GitHub organization](https://github.com/is-a-good-dev)
- [Report issues](https://github.com/is-a-good-dev/register/issues)
- [Contact](mailto:will@is-a-good.dev)

---

<sub>Last reviewed: November 29, 2026. Information is based on publicly available documentation and source code. Registration and DNS functionality have not been independently tested.</sub>

[Return to directory](../README.md)
