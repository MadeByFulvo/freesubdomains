```text
  __                         _         _                       _
 / _|                       | |       | |                     (_)
| |_ _ __ ___  ___ ___ _   _| |__   __| | ___  _ __ ___   __ _ _ _ __  ___
|  _| '__/ _ \/ _ \/ __| | | | '_ \ / _` |/ _ \| '_ ` _ \ / _` | | '_ \/ __|
| | | | |  __/  __/\__ \ |_| | |_) | (_| | (_) | | | | | | (_| | | | | \__ \
|_| |_|  \___|\___||___/\__,_|_.__/ \__,_|\___/|_| |_| |_|\__,_|_|_| |_|___/
```

# js.org

**Free subdomains for the JavaScript ecosystem and its community.**

[Website](https://js.org/) / [Register](https://github.com/js-org/js.org) / [Documentation](https://github.com/js-org/js.org/wiki)

---

## Overview

JS.ORG is a community-driven service established in 2015 that provides free subdomains for JavaScript-related projects, libraries, frameworks and developer tools. Registrations are managed through GitHub pull requests, with DNS infrastructure provided by Cloudflare.

| Feature | Details |
| :--- | :--- |
| **Provider** | JS.ORG |
| **Example** | `project.js.org` |
| **Price** | Free |
| **Registration** | GitHub pull request |
| **Approval** | Manual |
| **Approval time** | Typically within 24 hours, according to the provider |
| **Account required** | GitHub |
| **DNS delegation** | Not offered through standard registration |
| **HTTPS** | Supported |
| **Infrastructure** | Cloudflare |
| **Renewal requirements** | Website must remain functional and eligible |
| **Established** | 2015 |

## Available extensions

| Extension | Price |
| :--- | :--- |
| `.js.org` | Free |

Subdomains must be associated with an eligible JavaScript-related project and follow the provider's naming guidelines.

## DNS support

| Record | Availability |
| :--- | :--- |
| `A` | Not documented for standard registration |
| `AAAA` | Not documented for standard registration |
| `CNAME` | Supported |
| `MX` | Not documented for standard registration |
| `TXT` | Not documented for standard registration |
| `NS` | Not offered through standard registration |
| `URL` | Automatic external redirects prohibited |

The standard registration process uses CNAME records. Other DNS configurations should not be assumed to be available without maintainer approval.

## Registration

1. Visit [js.org](https://js.org/).
2. Deploy your JavaScript-related website using a compatible hosting provider.
3. Choose an available and appropriate subdomain.
4. Configure the custom domain through your hosting provider.
5. Fork the [registration repository](https://github.com/js-org/js.org).
6. Add your subdomain and its destination to `cnames_active.js`.
7. Submit a pull request.
8. Wait for the maintainers to approve your registration.

Read the official [contribution guidelines](https://github.com/js-org/js.org/blob/master/CONTRIBUTING.md) before submitting your request.

## Supported hosting platforms

- GitHub Pages
- Cloudflare Pages
- Vercel
- Netlify
- Render
- GitLab Pages
- Replit
- GitBook
- Surge
- Read the Docs
- Azure Static Web Apps

Other hosting providers may be compatible if they support custom domains through CNAME records.

## Eligibility

Projects must have a meaningful connection to the JavaScript ecosystem.

### Accepted projects

- JavaScript libraries
- JavaScript frameworks
- npm packages
- Documentation websites
- JavaScript development tools
- JavaScript community resources

### Restricted projects

- Personal portfolios
- Unrelated personal websites
- Empty or unfinished websites
- Automatic external redirects
- Websites without a meaningful connection to JavaScript

Using JavaScript to build a website does not automatically make it eligible for registration.

## Advantages and limitations

| Advantages | Limitations |
| :--- | :--- |
| Completely free registration | JavaScript-related projects only |
| Short and recognizable extension | Manual approval required |
| Established since 2015 | GitHub account required |
| Open-source registration system | Limited DNS configuration |
| Multiple compatible hosting providers | Personal portfolios prohibited |
| Cloudflare DNS infrastructure | Inactive websites may be removed |
| HTTPS compatibility | No guaranteed service availability |

## Resources

- [Official website](https://js.org/)
- [Registration repository](https://github.com/js-org/js.org)
- [Documentation](https://github.com/js-org/js.org/wiki)
- [Contribution guidelines](https://github.com/js-org/js.org/blob/master/CONTRIBUTING.md)
- [Registered subdomains](https://github.com/js-org/js.org/blob/master/cnames_active.js)
- [Subdomain naming guidelines](https://github.com/js-org/js.org/wiki/Subdomain-Determination)
- [Supported hosting providers](https://github.com/js-org/js.org/wiki/3rd-party-hosts)
- [Terms of service](https://js.org/terms.html)
- [Report issues](https://github.com/js-org/js.org/issues)
- [Contact](mailto:admin@js.org)

---

<sub>Last reviewed: November 29, 2026. Information is based on publicly available documentation. Registration and DNS functionality have not been independently tested.</sub>

[Return to directory](../README.md)
