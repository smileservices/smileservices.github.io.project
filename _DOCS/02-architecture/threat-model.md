# Threat model

Assets, adversaries, threats, and mitigations for SmileServices.dev. Keep this
short enough to be read; it is a working document, not a compliance artifact.

## Assets

| Asset | Why it matters | Where it lives |
|---|---|---|
| Site availability / correctness | It is the sales surface; downtime loses leads | GitHub Pages, `gh-pages` |
| Contact submissions (email + message) | Personal data; losing or leaking them harms trust and privacy | Formspree → agency inbox |
| Source repositories + deploy access | Whoever controls them controls the published site | GitHub |
| Brand/legal identity | Misrepresentation is a legal/reputational risk | Footer, contact modal |
| Visitor privacy | Third-party requests leak IP/UA | Google Fonts, Formspree |

## Adversaries

| Adversary | Capability | Motivation |
|---|---|---|
| Opportunistic attacker | Public internet, automated scanners | Defacement, phishing, spam |
| Spammer | Can submit public forms | Abuse of the contact form |
| Compromised dependency | Supply-chain access to build tooling | Inject content into the build |
| Insider / former contributor | Repo or deploy access | Unauthorized publish |

## Threats

| ID | Threat | Asset | Mitigation | Residual risk |
|---|---|---|---|---|
| T1 | Form spam / abuse | Contact submissions | Formspree spam filtering; required fields | Some spam may pass; no captcha |
| T2 | Leaked submission data | Personal data | Data only transits Formspree; not stored in repo | Depends on Formspree account security |
| T3 | Defacement via compromised deploy creds | Site | Protect GitHub account (2FA), review pushes to `gh-pages` | Accepted |
| T4 | Malicious third-party script | Visitor | No analytics configured; only Google Fonts CSS is loaded | A font host compromise is out of our control |
| T5 | Stale/misleading content | Brand | Content review before publish | Accepted |
| T6 | Build supply-chain compromise (`node-sass`, npm) | Build output | Committed CSS artifact; minimal dependencies | `npm install` still fetches packages |

## Trust boundaries

- **GitHub → GitHub Pages** — only repo content crosses; enforced by branch
  protection and account security.
- **Browser → Formspree** — personal data crosses to a third party; governed by
  Formspree's DPA and our privacy notice.
- **Browser → Google Fonts** — visitor metadata crosses to Google; no consent
  gate currently.

## Open questions

- [ ] Do we need a captcha/extra spam control beyond Formspree defaults?
  (non-blocker)
- [ ] Should Google Fonts be self-hosted to avoid the third-party request?
  (non-blocker, see `../06-compliance/`)
