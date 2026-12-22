# Brown Cyber Services

I'm Daniel Brown, a former Army cyber officer and threat hunter. I run an independent cybersecurity consultancy in Colorado. When you hire Brown Cyber Services, you work directly with me.

I help teams decide what an AI agent can safely access, hunt for signs of compromise in their networks, and prioritize fixes to system configurations.

[Discuss a project](mailto:contact@browncyber.com) · [Consulting services](https://browncyber.com/#services) · [Research](https://browncyber.com/#research)

## Tools and detections

| Project | What you can do with it |
| --- | --- |
| [Agent Exposure Check](https://github.com/browncyber/agent-exposure-check) | Check your own infrastructure for exposed AI services and hidden instructions aimed at agents. Runs as one Python file with no third-party dependencies. |
| [Hermes Injection Range](https://github.com/browncyber/hermes-injection-range) | See how your Hermes agent handles instructions hidden in documents. The scorecard shows which actions it tried to take across eight scenarios. |
| [BCS Detections](https://github.com/browncyber/detections) | Use Sigma rules to flag suspicious crawler behavior and requests for sensitive files. I tested the rules against 4,733 requests from my honeypots. |

## Selected research

**Where does an agent get its instructions?** While building Measured Context, a startup check for changes to an agent's identity and policy, I found that a writable configuration file could redirect where Hermes Agent loaded both on restart. I reported the issue and verified a proposed fix against my original reproduction. [Read the report](https://github.com/NousResearch/hermes-agent/issues/144685) · [See the merged fix](https://github.com/NousResearch/hermes-agent/pull/154574)

**How much crawler traffic comes from AI agents?** Stormseer tracks activity on the public internet. In October, I traced its largest spike to an agent fleet documented by the swarmchasers. I also saw scanners claiming to be AI crawlers. Those observations led to the crawler rules in BCS Detections. [Read Agent Weather, October 2026](https://browncyber.com/research/uqscan-one-pipeline.html)

**What does Windows store about a device?** I compared the public court record on Microsoft's Global Device Identifier with measurements from six lab machines. [Read The Windows GDID, Measured](https://browncyber.com/research/windows-gdid.html)

## Learning resources

- [AI 101](https://learn.browncyber.com/) is a free, self-paced course on how AI systems work, where they fail, and how to check their output.
- [Hermes, Harnesses and AI](https://browncyber.com/research/agent-harness-primer.html) explains how an agent uses tools and where to limit its permissions.
- [Red Thread](https://browncyber.com/tools/red-thread/) is a guided reading list on AI agents and security.

I limit active testing to systems I own or have permission to assess. I disclose research canaries where I place them.

[Research correspondence](mailto:research@browncyber.com) · [Brown Cyber Services Inc.](https://browncyber.com) · Colorado, USA
