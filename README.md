# premanshu-hunts

Cyber threat intelligence portfolio of Premanshu Sinha: one threat actor profile and five identity attack hunts in KQL for Microsoft Sentinel and Defender XDR, mapped to MITRE ATT&CK.

**Live site:** https://iampremanshusinha.github.io/premanshu-hunts/

**Certifications:** AZ-500 · SC-200 · CLF-C02

| Research | Question it answers | Queries |
|---|---|---|
| [Storm-0501 profile](https://iampremanshusinha.github.io/premanshu-hunts/research/storm-0501-profile.html) | Where can you catch an extortion group moving from the office network into Azure? | [4 detections](research/storm-0501) |
| [AitM phishing](https://iampremanshusinha.github.io/premanshu-hunts/research/aitm-phishing-hunt.html) | Is one session being used from two networks? | [4 hunts](research/queries) |
| [Token replay](https://iampremanshusinha.github.io/premanshu-hunts/research/token-replay-hunt.html) | Was a token issued to one network and used from another? | [3 hunts](research/token-replay) |
| [OAuth consent](https://iampremanshusinha.github.io/premanshu-hunts/research/oauth-consent-hunt.html) | Which risky apps were approved, and what did they do? | [3 hunts](research/oauth-consent) |
| [Privilege escalation](https://iampremanshusinha.github.io/premanshu-hunts/research/privilege-escalation-hunt.html) | What did a new admin change in the first 24 hours? | [3 hunts](research/privilege-escalation) |
| [Persistence](https://iampremanshusinha.github.io/premanshu-hunts/research/persistence-hunt.html) | What was added soon after a risky sign-in? | [3 hunts](research/persistence) |

## Status

The queries are written from public documentation and passed Microsoft's KQL syntax check. They have **not been run in a lab yet**. Each `tests` folder, and `research/queries/05-logic-test.kql`, holds logic tests that use made-up rows, so you can run them in any KQL environment without real data.

Everything here uses public sources only. No employer or client data.
