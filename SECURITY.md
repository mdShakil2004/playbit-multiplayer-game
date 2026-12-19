# Security Policy

The security of Playbit and its players matters. Thank you for taking the time to report issues responsibly.

## Supported Versions

Playbit is actively maintained. Security fixes are applied to the latest version on the default branch.

| Version | Supported |
|---|:---:|
| Latest (default branch) | ✅ |
| Previous versions | ❌ |

## Reporting a Vulnerability

> ⚠️ **Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

### Preferred: GitHub Private Vulnerability Reporting

Submit a confidential report here: [**Report a vulnerability**](../../security/advisories/new)

This option is available when private vulnerability reporting is enabled for the repository.

### Alternative: Contact the maintainer

If private reporting is unavailable, contact the repository maintainer directly:

- **Email:** `your-email@example.com` *(replace with your contact address)*
- **GitHub:** [@y-haviv](https://github.com/y-haviv)

### What to include

A good report helps us fix the issue faster. Please provide:

| Detail | Description |
|---|---|
| **Summary** | A clear description of the vulnerability |
| **Affected components** | Relevant modules, services, or dependencies (for example Firestore rules, authentication flow, presence handling, avatar uploads) |
| **Steps to reproduce** | Detailed, step-by-step instructions or a proof of concept |
| **Impact** | What an attacker could achieve and who would be affected |
| **Suggested fix** | Proposed mitigation or patch, if you have one |

> 🔑 **Never include real credentials, API keys, or private user data in your report.** Redact them or use test accounts.

## What to Expect

After you submit a report, we aim to follow this process:

1. **Acknowledgement:** we confirm receipt within **7 days**.
2. **Assessment:** we validate the issue and determine severity.
3. **Fix:** we develop and test a patch on the default branch.
4. **Disclosure:** we coordinate with you on when to publish details, and credit you if you wish.

*These timelines are good-faith targets for a volunteer-maintained project, not guarantees.*

## Scope

**In scope**

- Authentication and account handling
- Room creation, joining, and room-code handling
- Game state synchronization and presence (Firestore / Realtime Database)
- Avatar upload flow
- Exposure of secrets or sensitive configuration in the repository
- Vulnerable dependencies with a demonstrable impact on Playbit

**Out of scope**

- Vulnerabilities in third-party services themselves (Firebase, Cloudinary, etc.). Please report those to the vendor.
- Issues that require a rooted or jailbroken device, or physical access to an unlocked device
- Social engineering, spam, or denial-of-service through sheer traffic volume
- Findings from automated scanners with no demonstrated impact
- Sandbox mode (`DEBUG_MODE=true`) behavior, which is for local development only and uses fake services

## Responsible Disclosure

Please give the maintainer reasonable time to investigate and fix the issue before disclosing it publicly. We appreciate security research and contributions that help keep Playbit and its users safe.

### Safe harbor

We will not pursue action against researchers who act in good faith, which means you:

- Make a good-faith effort to avoid privacy violations, data destruction, and service disruption
- Test only against your own accounts and your own Firebase/Cloudinary projects, never other players' data or production systems you don't own
- Report the issue promptly and keep details private until it is resolved

## Security Notes for Users and Contributors

- Never commit `.env` files, `google-services.json`, `GoogleService-Info.plist`, or any private keys. These are excluded in `.gitignore`.
- Use your own Firebase and Cloudinary projects when running or testing Playbit.
- Configure strict Firestore and Realtime Database security rules for any deployment.
- If you accidentally commit a secret, treat it as compromised: **rotate it immediately**, then remove it from the repository history.
- Keep dependencies current: run `flutter pub outdated` and update regularly.

Thank you for helping keep Playbit safe. 💙
