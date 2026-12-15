# Security Policy

| Topic | In short |
| --- | --- |
| **Report** | The Security tab of the repository, or security@daytona.io |
| **Acknowledgment** | Within 5 business days |
| **Initial assessment** | Within 10 business days |
| **Fix target** | 90 days, extended once to at most 180 days |
| **Public disclosure** | See [When a researcher may disclose](#when-a-researcher-may-disclose) |
| **Rewards** | $100 to $1,000 for Tier 1 findings |
| **Safe harbor** | Good-faith research on Tier 1 and Tier 2 is authorized, under the conditions in [Safe Harbor](#safe-harbor) |

This table is a summary. The sections below are the policy.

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
- Do not disclose a finding publicly before we release a fix for it, unless we agree in writing or the Disclosure Timeline below allows it

Researchers are expected, as always, to comply with all applicable laws.

The authorization does not cover denial of service, social engineering, physical security testing, or testing that sends unsolicited messages or degrades service for other users (exclusions 3, 5, 6, and 16). It does not cover systems that Daytona does not own or operate.

Research within that scope that meets these conditions and stays within these limits is covered research. We consider covered research to be:

- Authorized under applicable anti-hacking laws, such as the U.S. Computer Fraud and Abuse Act.
- Authorized under applicable anti-circumvention laws, such as the U.S. Digital Millennium Copyright Act. We will not bring a claim against a researcher for circumventing technology controls in covered research.
- Exempt from the restrictions in our Terms of Service ([daytona.io](https://www.daytona.io/terms-of-service), [daytona.com](https://www.daytona.com/terms-of-service)) that would otherwise prohibit it.
  - We waive those restrictions for covered research only.
  - Where this section and the Terms conflict for covered research, this section takes precedence.
  - For covered research, this policy is the written permission that the Acceptable Use Policy in the Terms requires for probing, scanning, or testing the vulnerability of a Daytona system.
  - All other provisions of the Terms continue to apply, subject to the commitment below not to pursue legal action.
  - Automated abuse controls apply to all accounts, including accounts used for research.
- Lawful, helpful to the security of Daytona and its users, and conducted in good faith.

We will not pursue, or voluntarily support, legal action of any kind against a researcher for covered research, or for an accidental, good-faith violation of this policy.

This safe harbor covers the legal claims that Daytona controls. It does not bind third parties. If legal action is initiated by a third party against a researcher for covered research, we will take steps to make it known that the research was authorized.

A researcher who is not sure whether planned research is covered should ask us at [security@daytona.io](mailto:security@daytona.io) before continuing.

## Disclosure Timeline

We follow a coordinated disclosure process:

- **90 days** — We target remediation within 90 days of receiving a report. If a fix needs longer, we extend the deadline once, to at most 180 days after we received the report.
- **30 days post-patch** — After we release a fix, the researcher may disclose publicly. We ask researchers to wait 30 days first, so that users can update. This is a request: a disclosure made after the fix is released, but before the 30 days end, does not break the Safe Harbor conditions.
- **No response** — If we fail to acknowledge or respond to a report within 90 days, the researcher may proceed with public disclosure after providing 14 days advance written notice to security@daytona.io.

### When a researcher may disclose

- **Fix released** — The researcher may disclose. We ask for a 30-day wait first, unless we release the fix after the deadline.
- **No fix by the deadline** — The researcher may disclose after 14 days advance written notice. Disclosure deadline, below, sets the date.
- **Report declined** — The researcher may disclose after 14 days advance written notice, except for a report that we close under exclusion 3, 5, 6, or 16.
- **No response for 90 days** — The researcher may disclose after 14 days advance written notice.

This list is a summary and adds no rule. The rest of the Disclosure Timeline section decides. The "No fix by the deadline" and "Report declined" rows apply only to reports that we receive on or after 16 December 2026 (UTC).

### Disclosure deadline

The deadline for a report is 90 days after we receive it (UTC).

If a fix needs more than 90 days, for example because it needs an architectural change or a release coordinated with a third party, we tell the researcher in writing before the 90 days end, with the reason and the new date. We extend once, and the new date is at most 180 days after we received the report. The new date is the deadline only if we gave it in writing before the 90 days ended.

If we have neither released a fix nor declined the report by the deadline, the researcher may disclose publicly after providing 14 days advance written notice to security@daytona.io.

A fix is released when it runs in production on the hosted platform or, for an open-source repository, when it is published in a release. If an issue affects both, the fix is released when both have happened. We tell the researcher in writing when we release the fix. When we release a fix after the deadline, we do not ask for the 30-day wait.

### Duplicate reports

A report that we close as a duplicate is not declined.

- Its deadline is the deadline of the first report of the same issue, and we tell the researcher that date when we close the duplicate.
- For a first report from before 16 December 2026, see Earlier reports below.
- If we later extend or decline the first report, we tell the researcher of the duplicate in writing, and the change applies to the duplicate from that day.
- If we declined the first report and the later report gives us no new reason to accept it, we close the later report with the same reason and not as a duplicate.
- If we close a report as a duplicate of our own internal finding and no researcher reported the issue earlier, the report keeps its own deadline.

### Declined reports

A declined report is a report that we close for one of these four reasons: it is not valid, it describes intended behavior, it is out of scope (Tier 3), or it falls under Excluded Submission Types. A report is not valid when we cannot reproduce it or when it does not show a security vulnerability.

If a report fits an exclusion and another reason, we close it under the exclusion. The reason that we give in writing when we close the report is the reason that counts.

A valid report that we decide not to fix is not declined, and the deadline applies to it.

The researcher may disclose a declined report publicly after providing 14 days advance written notice to security@daytona.io. This rule does not apply to a report that we close under exclusion 3, 5, 6, or 16 (denial of service, social engineering, physical security testing, and spam or service degradation). The researcher may disclose such a report only where another rule in the Disclosure Timeline section allows it, for example after we release a fix.

### Permitted disclosure

A public disclosure that the Disclosure Timeline section allows does not break the Safe Harbor conditions, and we will not pursue, or voluntarily support, legal action because of it. These rules apply:

- The researcher may send the 14-day notice only after the deadline has passed, after we have declined the report, or after 90 days without a response. A notice sent earlier does not count.
- The permission covers the vulnerability details that the researcher sent us. It does not cover user data or credentials. Where the disclosure needs a notice, it does not cover details sent after the notice. The other Safe Harbor conditions still apply to what the researcher publishes.
- A decision that we make after the deadline, or after the researcher sent a notice that counts, does not remove the permission.
- The permission covers the disclosure only. It does not make the Safe Harbor section cover testing that the section does not cover, such as testing of a Tier 3 repository.
- This policy gives no permission on behalf of a third party. A vulnerability in third-party code or in a third-party service must be reported to its owner, and the owner's disclosure policy applies.

### Earlier reports

The 90 days item and the Disclosure deadline, Duplicate reports, and Declined reports subsections apply to reports that we receive on or after 16 December 2026 (UTC).

For earlier reports, we target remediation within 90 days of a validated report and communicate any longer timeline to the researcher.

When a researcher sends their own earlier report again, the new report follows the rules for earlier reports. When a different researcher reports an issue that an earlier report covers, that report counts as the first report of the issue under Duplicate reports, and it has its own deadline. We say which case applies when we close the report.

The rest of the Disclosure Timeline section, and the definition of a released fix, apply to all reports.

## Rewards

We offer rewards from $100 to $1,000 for valid, original findings that demonstrate real security impact to the Daytona platform (Tier 1). Severity, exploitability, and report quality are all considered.

Rewards are not offered for Tier 3 reports. They are offered for Tier 2 reports only when the finding also demonstrates impact to the hosted platform.

Duplicate reports are credited to the first submission. If Daytona documented an issue through its own testing or review before it received a report of that issue, the report is closed as a duplicate of the internal finding and is not eligible for a reward.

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
