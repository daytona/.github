# Security Policy

## Reporting a Vulnerability

At Daytona, we take security seriously. If you believe you have found a security vulnerability in any Daytona-owned repository or service, please report it responsibly.

**Please do NOT report security vulnerabilities through public GitHub issues.**

Report vulnerabilities through either channel:

- **GitHub**: use the "Report a vulnerability" button in the Security tab of the repository where you found the issue
- **Email**: [security@daytona.io](mailto:security@daytona.io), for issues affecting the Daytona platform or anything not tied to a specific repository

Please include:

- Description of the vulnerability
- Steps to reproduce
- Impact assessment
- Any relevant screenshots or proof-of-concept

We will acknowledge receipt within 5 business days and provide an initial assessment within 10 business days.

## Scope

**Tier 1: Daytona platform and official client software.** Assessed with priority and eligible for discretionary reward:

- app.daytona.io and app.daytona.com (Daytona v2), including the web applications and management interfaces
- All documented and undocumented API endpoints of the hosted service, including api.daytona.com (Daytona v2)
- Sandbox runtime isolation: escape from sandbox to host, cross-tenant access, isolation boundary bypasses
- Authentication and authorization: SSO, API key management, session handling, privilege escalation across accounts or organizations
- Secrets management: scoped secret injection, unauthorized access to secrets, leakage across sandbox boundaries
- Official SDKs and CLI: the [daytona/clients](https://github.com/daytona/clients) repository

**Tier 2: maintained open-source repositories.** Actively maintained repositories under the daytona and daytonaio GitHub organizations, such as integrations. Valid reports are remediated and acknowledged directly to the reporter. Monetary rewards are not offered for this tier unless the finding also demonstrates impact to the hosted platform.

**Tier 3: out of scope.**

- Forks of third-party projects: report issues in upstream code to the upstream project
- Archived and legacy repositories: no fixes will be issued
- Content, documentation, sample, and demo repositories, except where a finding demonstrates impact to the hosted platform

The presence of this security policy on a repository does not, by itself, place that repository in reward scope.

## Excluded Submission Types

The following categories are excluded from this program. Reports in these categories will be closed without further assessment unless they demonstrate impact beyond what is described.

1. **In-sandbox privilege escalation, root access, or capability use** — Daytona sandboxes provide full root access inside the sandbox by design. Findings that chain to host escape or cross-sandbox access remain in scope.
2. **Findings within the reporter's own sandbox** that do not demonstrate impact beyond that sandbox's isolation boundary.
3. **Denial of service** — DoS, DDoS, resource exhaustion, volumetric testing, or network flooding.
4. **Rate limiting observations** that do not demonstrate resource exhaustion, financial impact, or abuse potential.
5. **Social engineering** — phishing, vishing, pretexting, or any form of social engineering targeting Daytona employees or users.
6. **Physical security testing** of offices, data centers, or personnel.
7. **Marketing and documentation sites** — findings against www.daytona.com and www.daytona.io, including their /docs paths and the hosts that redirect to them (daytona.com, daytona.io and docs.daytona.io), excluding subdomain takeover vulnerabilities.
8. **Third-party services** — vulnerabilities in services or platforms not owned or operated by Daytona.
9. **Known public files or directories** — e.g., robots.txt, .well-known, or other intentionally public resources.
10. **DNSSEC or TLS cipher suite configuration suggestions** without a demonstrated exploit path.
11. **Missing Secure/HTTPOnly flags** on non-sensitive cookies.
12. **CSRF on unauthenticated or public-facing forms.**
13. **Outdated browsers and platforms** — vulnerabilities only affecting unpatched or end-of-life software.
14. **Automated scan output** — reports generated solely by automated tools without validated proof of impact.
15. **Best practice recommendations** without demonstrable security impact.
16. **Spam or service degradation** — testing that results in sending unsolicited messages or degradation of service to other users.
17. **Downstream kernel and OS-package CVEs** — vulnerabilities inherited from the upstream Linux kernel or distribution packages running on sandbox runtimes, reported by CVE identifier or version comparison. Daytona tracks the distribution security stream and updates runner kernels to the latest available release. Such reports are in scope only where the researcher demonstrates the CVE defeats sandbox isolation in Daytona's runtime — host escape or cross-tenant access, per the Scope section. Triggering or crashing a kernel to prove a version is affected falls under exclusion 3 (Denial of service).
18. **Email and DNS configuration** — SPF, DKIM, DMARC, MTA-STS, TLS-RPT, or CAA findings, and email spoofing claims, without a demonstrated exploit path.
19. **Banner and version disclosure** — server banners, version strings, or headers that reveal the software in use (such as `Server`), without a demonstrated exploit path.

## Supported Versions

The hosted Daytona platform is continuously deployed; reports are assessed against current production. For open-source repositories we accept reports against the latest release of each maintained release line. The [daytona/clients security policy](https://github.com/daytona/clients/blob/main/SECURITY.md#supported-versions) lists the release lines of the SDKs and CLI.

## Test Traffic

Put your email address in the `User-Agent` header of your test traffic, so that we can match the traffic to your report.

## Safe Harbor

Daytona authorizes good-faith security research on the services and assets in Tier 1 and Tier 2 of the Scope section, and on Daytona-owned domain names for subdomain takeover findings, by researchers who:

- Make a good-faith effort to avoid privacy violations, data destruction, and service disruption
- Only access data to the extent necessary to demonstrate the vulnerability
- Test only against organizations, accounts, and sandboxes they own or created for testing; on encountering data belonging to another tenant, stop immediately, do not access it further, and include that in the report
- Do not exfiltrate, retain, or disclose any user data encountered during research
- Report findings promptly through the channels listed above
- Do not disclose findings publicly before coordinated resolution, unless the Disclosure Timeline below allows it

Researchers are expected, as always, to comply with all applicable laws.

The authorization does not cover denial of service, social engineering, physical security testing, or testing that sends unsolicited messages or degrades service for other users (exclusions 3, 5, 6, and 16). It does not cover systems that Daytona does not own or operate.

Research within that scope that meets these conditions and stays within these limits is covered research. We consider covered research to be:

- Authorized under applicable anti-hacking laws, such as the U.S. Computer Fraud and Abuse Act.
- Authorized under applicable anti-circumvention laws, such as the U.S. Digital Millennium Copyright Act. We will not bring a claim against a researcher for circumventing technology controls in covered research.
- Exempt from the restrictions in our Terms of Service ([daytona.io](https://www.daytona.io/terms-of-service), [daytona.com](https://www.daytona.com/terms-of-service)) that would otherwise prohibit it. We waive those restrictions for covered research only. Where this section and the Terms conflict for covered research, this section takes precedence. For covered research, this policy is the written permission that the Acceptable Use Policy in the Terms requires for probing, scanning, or testing the vulnerability of a Daytona system. All other provisions of the Terms continue to apply, subject to the commitment below not to pursue legal action. Automated abuse controls apply to all accounts, including accounts used for research.
- Lawful, helpful to the security of Daytona and its users, and conducted in good faith.

We will not pursue, or voluntarily support, legal action of any kind against a researcher for covered research, or for an accidental, good-faith violation of this policy.

This safe harbor covers the legal claims that Daytona controls. It does not bind third parties. If legal action is initiated by a third party against a researcher for covered research, we will take steps to make it known that the research was authorized.

A researcher who is not sure whether planned research is covered should ask us at [security@daytona.io](mailto:security@daytona.io) before continuing.

## Disclosure Timeline

We follow a coordinated disclosure process:

- **90 days** — We target remediation within 90 days of receiving a report.
- **180 days** — If a fix needs more than 90 days, for example because it needs an architectural change or a release coordinated with a third party, we tell the researcher in writing before the 90 days end, with the reason and the new date. We extend once, and the new date is at most 180 days after we received the report. The deadline is 90 days after we receive the report (UTC), or the later date that we gave the researcher before the 90 days ended. If we have neither fixed the issue nor declined the report (defined below) by the deadline, the researcher may disclose publicly after providing 14 days advance written notice to security@daytona.io.
- **30 days post-patch** — After a fix is released, we ask that researchers wait 30 days before public disclosure to allow users to update. After the 30 days, the researcher may disclose publicly. The wait does not apply when we release the fix after the deadline has passed.
- **No response** — If we fail to acknowledge or respond to a report within 90 days, the researcher may proceed with public disclosure after providing 14 days advance written notice to security@daytona.io.

We decline a report when we close it as not valid, as intended behavior, as out of scope (Tier 3), or under Excluded Submission Types. The reason that we give in writing when we close the report decides which of these applies. When an exclusion applies, we close the report under that exclusion. A report that we close as a duplicate is not declined, and the deadline applies to it.

If we decline a report as not valid, as intended behavior, or as out of scope, the researcher may disclose it publicly after providing 14 days advance written notice to security@daytona.io. This does not apply to a report that we close under Excluded Submission Types.

The 90 days and 180 days items and the rules for declined reports apply to reports that we receive on or after 16 December 2026. For earlier reports, we target remediation within 90 days of a validated report and communicate any longer timeline to the researcher. The other items apply to all reports.

## Rewards

We offer rewards from $100 to $1,000 for valid, original findings that demonstrate real security impact to the Daytona platform (Tier 1). Severity, exploitability, and report quality are all considered. Rewards are not offered for Tier 3 reports. They are offered for Tier 2 reports only when the finding also demonstrates impact to the hosted platform. Duplicate reports are credited to the first submission. If Daytona documented an issue through its own testing or review before it received a report of that issue, the report is closed as a duplicate of the internal finding and is not eligible for a reward.

## SSH Host Key Verification

SSH connections to sandboxes on `app.daytona.io` terminate at `ssh.app.daytona.io`. The gateway presents a single Ed25519 host key, published here so that clients can verify it out of band rather than accepting it on first connection.

```
SHA256:A1Q6sAQohGVYSNJt8rInS/gjF3Hd0Yp33d0HymhdEV8
```

As a `known_hosts` entry:

```
ssh.app.daytona.io ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIM9Fx4ppJ0ehZyJkC8dYxsgN7aXgF+74ry9M5h2rHVJg
```

To check what the gateway is presenting against the fingerprint above:

```
ssh-keyscan ssh.app.daytona.io 2>/dev/null | ssh-keygen -lf -
```

A mismatch means the connection is not terminating at our gateway. Do not accept the key, and report it to [security@daytona.io](mailto:security@daytona.io).

Clients that support strict, non-interactive verification should seed the entry above rather than relying on trust on first use. An entry in `~/.ssh/known_hosts` applies wherever OpenSSH reads that file; tooling that keeps its own `known_hosts` file should be pointed at one containing the entry above.

**Rotation.** When this key is rotated, the replacement is published here before it is served, and both keys remain published for at least 30 days afterward, so a pinned client is never left with only a retired key. `known_hosts` accepts multiple entries for the same host, so both can be seeded at once.

**Scope.** This key covers `ssh.app.daytona.io`, the gateway used by Daytona's shared regions. Organizations on a dedicated or self-hosted region connect to a gateway with its own host key, published to those organizations directly. Daytona v2 sandboxes connect to the regional gateway that the API returns for each sandbox; those gateways present their own host keys, which this key does not cover.
