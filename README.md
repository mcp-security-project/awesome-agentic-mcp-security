# Awesome Agentic MCP Security [Awesome](https://awesome.re)

> Curated links on agentic AI and Model Context Protocol security: threats, research, tooling, labs, and learning resources.

Maintained and curated by **Vandana Verma Sehgal**.

Each topic page is a standalone reference with tables, summaries, and outbound links.

This list treats MCP as a new security boundary and curates 400+ resources across blogs, papers, talks, scanners, integrations, labs, CVEs, and videos. Each topic page is a standalone reference with tables, summaries, and outbound links.

## Contents

- [Highlights — start here](#highlights--start-here)
- [Project overview](#project-overview)
- [Blogs, whitepapers and research](#blogs-whitepapers-and-research)
- [Conference talks and briefings](#conference-talks-and-briefings)
- [Free trainings and courses](#free-trainings-and-courses)
- [GitHub repos and discovery](#github-repos-and-discovery)
- [Podcasts and webinars](#podcasts-and-webinars)
- [Security tooling](#security-tooling)
- [MCP security servers and integrations](#mcp-security-servers-and-integrations)
- [CVEs and advisories](#cves-and-advisories)
- [Vulnerable environments and labs](#vulnerable-environments-and-labs)
- [YouTube and video library](#youtube-and-video-library)
- [Code of Conduct](#code-of-conduct)

## Highlights — start here

If you only have a few minutes, these are widely-cited starting points across the list.

**Foundations**

- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification/2025-11-25) - Official MCP specification.
- [Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) - Confused deputy, token passthrough, SSRF, session hijacking, and scope minimization.
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) - Community risk taxonomy for MCP-enabled systems.
- [MCP Azure Security Guide](https://microsoft.github.io/mcp-azure-security-guide/) - Microsoft guide mapping the OWASP MCP Top 10 to concrete Azure mitigations.
- [MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) - OWASP cheat sheet covering tool trust, validation, and supply-chain hygiene.

**Foundational research and incidents**

- [Tool Poisoning Attacks](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) - Invariant Labs' early notification on malicious instructions hidden in tool descriptions.
- [Jumping the line: How MCP servers can attack you before you ever use them](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/) - Trail of Bits.
- [MCP Servers: The New Security Nightmare](https://equixly.com/blog/mcp-security-nightmare) - Equixly's widely-cited empirical vulnerability rates in popular MCP servers.
- [Building Secure MCP Servers: A Developer's Guide](https://snyk.io/articles/building-secure-mcp-servers/) - Snyk developer-focused guide.

**Hands-on**

- [Damn Vulnerable MCP Server (DVMCP)](https://github.com/harishsg993010/damn-vulnerable-MCP-server) - CTF-style lab for prompt injection, tool poisoning, rug pulls, and shadowing.
- [MCP Inspector RCE (CVE-2025-49596)](https://github.com/modelcontextprotocol/inspector/security/advisories/GHSA-7f8r-222p-6f5g) - Critical advisory in MCP developer tooling.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) - CLI scanner for prompt injection, tool poisoning, and toxic flows in agent and MCP configurations.

## Project overview

[See full overview →](mcp_overview.md)

Terminology, MCP as a trust boundary, threat framing, audience notes, and how the topic lists fit together with pointers to the MCP specification and OWASP MCP Top 10.

**Key risk areas covered:**
Data leakage, unauthorized actions, prompt injection chains, tool poisoning, supply chain compromise, shadow MCP servers, and weak monitoring/auditability.

## Blogs, whitepapers and research

[Browse all blogs and research →](mcp_blogs_whitepapers_academicpapers.md)

70+ blogs, whitepapers, standards, and academic papers with short summaries for theme-based reading. Includes Microsoft, Anthropic, Invariant Labs, Trail of Bits, Snyk, Wiz, OX Security, JFrog, CyberArk, Equixly, Red Hat, Stack Overflow, OWASP, and Cloud Security Alliance. Plus a chronological "Dated incidents" subsection covering AgentFlayer, mcp-remote RCE (CVE-2025-6514), MCPoison, Asana cross-tenant exposure, Cato CTRL PoCs, ANSI deception, and other notable incidents.

**Selected reading:**

- [Toxic Flow Analysis](https://invariantlabs.ai/blog/toxic-flow-analysis) - Invariant Labs.
- [Insecure credential storage plagues MCP](https://blog.trailofbits.com/2025/04/30/insecure-credential-storage-plagues-mcp/) - Trail of Bits.
- [The Cursor Agentic Jira MCP Attack Explained with Toxic Flow Analysis](https://lirantal.com/blog/cursor-jira-mcp-toxic-flow) - Liran Tal.
- [Is that allowed? Authentication and authorization in Model Context Protocol](https://stackoverflow.blog/2026/01/21/is-that-allowed-authentication-and-authorization-in-model-context-protocol/) - Stack Overflow Blog.

## Conference talks and briefings

[Browse all talks →](mcp_conference_talks.md)

30+ talks and briefings where MCP security is a primary focus, with speakers, venues, links to recordings or slides where public, and relevance to exploits, tool trust, or governance. Spans Black Hat USA, Black Hat Europe, Black Hat Asia, RSAC, OWASP, BSides, SecTor, and regional chapter events.

**Recent highlights:**
BlueHat Redmond 2026: [Securing the Future of AI: Securing MCP with Defense in Depth Patterns](https://www.youtube.com/watch?v=cVWB58kEt-Y). CoSAI at RSAC 2026: Securing MCP: Mitigating New Threats in Agentic AI Deployments (Sarah Novotny, Jason Clinton). Black Hat Europe 2025: [MCP Unchained: Compromising The AI Agent Ecosystem Via Its "Universal Connector"](https://github.com/Tencent/AI-Infra-Guard/blob/main/BHEU-25-MCP-Unchained-Compromising-The-AI-Agent-Ecosystem-Via-Its-Universal-Connector.pdf). Black Hat USA 2025: [From Prompts to Pwns: Exploiting and Securing AI Agents](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Lynch-From-Prompts-to-Pwns.pdf) (Becca Lynch, Rich Harang). OWASP GenAI @ RSAC 2026: Securing MCP: OWASP Best Practices - A Practical Guide (Idan Habler, Joshua Beck, Tomer Elias). BSides Seattle 2026: [MCP LFI in 60 Minutes (or Your Money Back)](https://bsides-seattle-2026.sessionize.com/session/1079777) (Kurt Boberg).

## Free trainings and courses

[Browse all trainings →](mcp_free_trainings_and_courses.md)

Free or low-barrier structured learning for MCP fundamentals and security-aware integration, with notes on format, duration, and sequencing. Organized by skill level (beginner, intermediate, advanced) and split between MCP fundamentals, MCP security, and company-sponsored trainings.

**Selected:**

- [Official MCP Documentation: Getting Started](https://modelcontextprotocol.io/docs/getting-started/intro) - Model Context Protocol project.
- [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) - Microsoft's open-source curriculum across multiple languages.
- [Model Context Protocol Course](https://huggingface.co/learn/mcp-course/unit0/introduction) - Hugging Face structured course.

## GitHub repos and discovery

[Browse all repos →](mcp_github_repos.md)

50+ official SDKs, reference servers, registries, discovery hubs, scanners, frameworks, and "awesome lists" with brief rationale and security-oriented caveats per row.

For official SDKs, reference servers, scanners, and discovery hubs, see the full catalog in `mcp_github_repos.md`.

## Podcasts and webinars

[Browse all podcasts and webinars →](mcp_podcasts_webinars.md)

Audio and live sessions on MCP security and related agentic risk, with metadata for discovery and executive-friendly context.

**Selected:**

- [OWASP MCP Top 10: 2026 Security Framework and MCP Security Certification](https://podcasts.apple.com/us/podcast/owasp-mcp-top-10-2026-security-framework-and-mcp/id1813726062?i=1000766440785) - Practical DevSecOps.
- [#249: The MCP Security Risks You Can't Afford to Ignore](https://techleadjournal.dev/episodes/249) - Tech Lead Journal / Ariel Shiftan (MCPTotal).
- [Vibe Hacking: AI-Driven C2 Operations with MCP](https://www.sans.org/webcasts/vibe-hacking-ai-driven-c2-operations-mcp) - SANS.
- [AI-Driven DevSecOps Part 1: Securing Coding Agents with MCP](https://www.sans.org/webcasts/ai-driven-devsecops-part-1) - SANS.
- [Lessons for Security Leaders From the MCP AI Supply Chain Crisis](https://www.ox.security/webinar/lessons-for-security-leaders-from-anthropics-mcp-failure/) - OX Security.

## Security tooling

[Browse all security tooling →](mcp_security_tools.md)

50+ scanners, monitors, policy and gateway controls, secrets and dependency checks, and related open-source utilities with deployment notes and safety warnings where relevant. Organized by category: MCP scanners, runtime monitoring, policy engines, secrets and dependency scanners, red team tools, and open-source observability.

See `mcp_security_tools.md` for 

- MCP scanners, 
- runtime monitoring/policy options, and 
- hardening utilities (with deployment notes and safety warnings).
- [Alook Claude Code Guardrails Builder](https://alook.ai/tools/claude-code-guardrails-builder) - Free browser-local generator for Claude Code `settings.json` deny rules and PreToolUse security hooks (by [Alook](https://github.com/alookai/alook), Apache-2.0).

## MCP security servers and integrations

[Browse all integrations →](mcp_security_servers_and_integrations.md)

60+ MCP servers that wrap AppSec and SAST tools, dependency and OSV data, reverse engineering and mobile stacks, threat intel APIs, cloud and identity platforms, SIEM platforms, and trust or reputation layers (including agent-market style integrations).

**Categories:**
Categories include 

- AppSec/SAST/dependencies, 
- reverse engineering/mobile, 
- threat intelligence/OSINT, 
- cloud/identity/zero-trust, 
- SIEM/security analytics, and 
- hosting/gateways/transport helpers.

## CVEs and advisories

[Browse MCP CVE catalogs →](mcp_cve.md)

Structured catalogs of published CVEs affecting MCP servers, clients, SDKs, and related tooling.

**Notable:**
See `mcp_cve.md` for [mcp-cve-project](https://github.com/mcp-security-project/mcp-cve-project) (**571** CVE rows synced; upstream README states **570** coverage) and [vulnerablemcp](https://github.com/vineethsai/vulnerablemcp).

## Vulnerable environments and labs

[Browse all labs →](mcp_vulnerable_environments_and_labs.md)

Intentionally vulnerable MCP setups, goats, CTF-style labs, and PoCs with setup hints, themes, and isolation reminders.

**Selected:**
See `mcp_vulnerable_environments_and_labs.md` for vulnerable labs and PoCs, plus isolation and safety notes.

## YouTube and video library

[Browse all videos →](mcp_youtube_videos.md)

Video primers and security-focused sessions with channel, speaker, date, duration, links, and suggested learning outcomes. Organized into general primers, security videos, demo and PoC content, and CVE / exploit walkthroughs.

**Selected:**

- [The OWASP MCP Top 10 — Every Risk Ranked and Explained](https://www.youtube.com/watch?v=GRuff6FSo5A) - StackOps AI.
- [Securing Model Context Protocol (MCP) with Vandana Verma (OWASP/Snyk)](https://www.youtube.com/watch?v=IKU153eICKk) - Long-form session on production MCP security.
- [First Look - OWASP MCP Top 10 - 2025](https://www.youtube.com/watch?v=P2NHzQdwpWI) - Vandana Verma.
- [MCP Security: Why Your AI Assistant Is an Insider Threat](https://www.youtube.com/watch?v=WCq7bylBbc8) - Liran Tal, Snyk.

### Contributors

We'd like to thank the following contributors for their valuable input:

- Rohit G (for sharing the mcp repo) and 
- Liran Tal (for sharing the mcp repo).
- Randall Degges (for sharing the incredible feedback and suggesting the changes).

## Code of Conduct

Community participation follows the [Code of Conduct](CODE_OF_CONDUCT.md).
