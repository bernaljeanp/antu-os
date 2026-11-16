# Incumbents and AI labs: agentic OS strategies for PCs (state as of 16 Nov 2026)

> Method note for the report writer: all findings below come from web-search result summaries. Direct page fetches failed for every host tried (network allowlist: en.wikipedia.org, support.microsoft.com, tech.yahoo.com, thenextweb.com, thejournal.com, implicator.ai, aaif.io), so no primary page was read in full. Claims are tagged **[SHIPPED]**, **[ANNOUNCED]**, **[REPORTED]** (anonymous-source press) or **[UNVERIFIED]** (single weak/secondary source). Treat exact dates, build numbers and prices as needing a primary-source check before publication.

## 1. What has Microsoft shipped or announced for "agentic Windows", and how did users/enterprises react?

### Takeaway
Microsoft built the most complete OS-level agent plumbing of any incumbent (agent workspace, per-agent accounts, native MCP, taskbar agents open to third parties), but it ships as opt-in/experimental, and the consumer-facing AI push triggered a backlash strong enough that Microsoft publicly scaled back Copilot surfaces during 2026 (March quality pledge; Copilot actions pulled from File Explorer Nov-Dec 2026). The direction (agent platform for enterprises) was kept; the "AI everywhere" consumer surface was reduced.

### Cited Findings

**Platform pieces (late 2025 announcements)**
- [ANNOUNCED, 16 Oct 2025] Microsoft published "Securing AI agents on Windows", introducing Copilot Actions (an agent that clicks, types and scrolls in apps/files) running in an "agent workspace". — [Windows Experience Blog](https://blogs.windows.com/windowsexperience/2025/10/16/securing-ai-agents-on-windows/)
- [SHIPPED as preview] Agent workspace runs agents in a separate Windows session in parallel to the user's; each agent runs under its own agent account, provisioned only when the user enables the feature; it is off by default, under Settings > System > AI components > Agent tools > "Experimental agentic features". — [Microsoft Support](https://support.microsoft.com/en-us/windows/ai/ai-features/experimental-agentic-features)
- Microsoft's own documentation warns of cross-prompt injection (XPIA), where malicious content in UI elements or documents can override agent instructions, and states a non-repudiation principle (agent actions observable and distinguishable from the user's). — [Microsoft Support](https://support.microsoft.com/en-us/windows/ai/ai-features/experimental-agentic-features); [Microsoft Learn, Windows security book](https://learn.microsoft.com/cs-cz/windows/security/book/operating-system-agentic-security)
- Press framed the feature as letting agents read some of the user's files (known folders). — [PC Gamer](https://www.pcgamer.com/software/windows/apparently-windows-11-becoming-agentic-ai-means-letting-the-bots-rummage-through-some-of-your-files)
- [ANNOUNCED, Ignite 18 Nov 2025] Public preview of native MCP support on Windows; two built-in agent connectors (File Explorer and System Settings); Agent Workspace in private preview; "Ask Copilot" and agents on the taskbar in preview; Windows 365 for Agents (agents on policy-controlled Cloud PCs). — [Windows Developer Blog](https://blogs.windows.com/windowsdeveloper/2025/11/18/ignite-2025-furthering-windows-as-the-premier-platform-for-developers-governed-by-security); [Petri](https://petri.com/windows-365-for-agents-ai-cloud-pcs-preview/); [VentureBeat](https://venturebeat.com/ai/microsoft-remakes-windows-for-an-era-of-autonomous-ai-agents)
- [ANNOUNCED, Ignite 2025] Agent 365, an enterprise control plane for agents, positioned for a future with "over 1 billion agents". — [Windows Central](https://www.windowscentral.com/microsoft/microsoft-doubles-down-on-agentic-ai-agent-365-prepares-for-a-future-with-over-1-billion-agents)

**2026 progress**
- [SHIPPED to Release Preview, 17 Apr 2026] Taskbar agent integration arrived in build 26200.8313; Microsoft confirmed agents were "still coming" to the taskbar ahead of public rollout; wider rollout reportedly planned with the May 2026 security update. The feature is not enabled by default. — [Windows Latest](https://www.windowslatest.com/2026/04/18/microsoft-confirms-ai-agents-are-still-coming-to-the-windows-11-taskbar-as-it-prepares-for-public-rollout/); [Pureinfotech](https://pureinfotech.com/windows-11-ai-agent-support-taskbar-search/)
- Third-party agents can register on the taskbar/search through the Windows.UI.Shell.Tasks API; Manus and Claude are named as examples, but results reportedly display only inside the Microsoft 365 Copilot app. — [Wccftech](https://wccftech.com/microsoft-continues-with-its-plan-to-bring-ai-agents-to-windows-11/); [Windows Latest](https://www.windowslatest.com/2026/04/18/microsoft-confirms-ai-agents-are-still-coming-to-the-windows-11-taskbar-as-it-prepares-for-public-rollout/)
- [UNVERIFIED, single blog] Intune policies can disable the taskbar agent surface, restrict which MCP servers can register, and gate third-party agent installs. — [beri.net](https://www.beri.net/article/windows-11-taskbar-agentic-mcp-enterprise-2026)
- [ANNOUNCED, Build, reported 3 Jun 2026] Microsoft positioned Windows "as a platform for AI agents", with expanded Windows AI APIs spanning CPU/GPU/NPU and new local models that run on-device. — [THE Journal](https://thejournal.com/articles/2026/06/03/microsoft-positions-windows-as-a-platform-for-ai-agents.aspx?p=1)
- [UNVERIFIED] Windows 11 26H2 is listed with a release date of 29 Sep 2026. — [Wikipedia, Windows 11 version history](https://en.wikipedia.org/wiki/Windows_11_version_history)

**Reaction and reversals**
- [Nov 2025] Windows chief Pavan Davuluri's post that Windows is "evolving into an agentic OS" drew such negative replies that he disabled replies; he later acknowledged "we know we have work to do on the experience". Critics cited privacy, bloat and loss of user control. — [4sysops](https://4sysops.com/archives/microsoft-faces-massive-backlash-over-windows-11-agentic-os-plans-the-ai-naysayers-come-out-of-hiding/); [ITPro](https://www.itpro.com/technology/artificial-intelligence/microsoft-is-unwavering-on-making-windows-an-agentic-os-)
- [REPORTED, 30 Jan 2026] Windows Central (Zac Bowden, anonymous sources): Microsoft was re-evaluating its Windows 11 AI push, planning to streamline or remove Copilot integrations in in-box apps such as Notepad and Paint; Recall was "under review", with sources saying Microsoft believed Recall in its current form had failed and was exploring ways to evolve it rather than scrap it. — [Windows Central](https://www.windowscentral.com/microsoft/windows-11/microsoft-is-reevaluating-its-ai-efforts-on-windows-11-plans-to-reduce-copilot-integrations-and-evolve-recall); [gHacks](https://www.ghacks.net/2026/01/31/microsoft-starts-dialing-back-windows-11-ai-features-after-user-backlash/)
- [ANNOUNCED, 20 Mar 2026] Davuluri's Windows quality post pledged to reduce Copilot integrations, starting with Photos, Widgets, Notepad and Snipping Tool, promising "less noise, less distraction, and more control" and to "be thoughtful about how and where we bring AI into Windows". — [TechCrunch](https://techcrunch.com/2026/03/20/microsoft-rolls-back-some-of-its-copilot-ai-bloat-on-windows); [Yahoo Tech](https://tech.yahoo.com/ai/copilot/articles/less-ai-microsoft-pledges-focus-150902173.html)
- The Notepad change was largely a rebrand: the Copilot menu became "writing tools" with the same functionality. — [Windows Central](https://www.windowscentral.com/microsoft/windows-11/microsoft-finally-begins-removing-copilot-from-notepad-on-windows-11-but-the-ai-still-persists)
- [ANNOUNCED, reported 21 Oct 2026] Microsoft is pulling 8 AI actions from File Explorer's right-click menu starting mid-November 2026, gone by December 2026, described as "simplifying"; the outlet ties this to the "Microslop" backlash. — [Windows Latest](https://www.windowslatest.com/2026/10/21/microsoft-is-now-scaling-back-copilot-in-windows-11-amid-microslop-backlash-pulling-8-ai-actions-from-file-explorer-and-calling-it-simplifying/)
- Recall: launch was delayed over a year for privacy reasons; snapshots are now encrypted in a VBS enclave and gated by Windows Hello. Signal (May 2025), Brave and AdGuard (Jul 2025) nevertheless block Recall by default, Brave judging residual risk too high. — [TechCrunch](https://techcrunch.com/2026/03/20/microsoft-rolls-back-some-of-its-copilot-ai-bloat-on-windows); [Brave](https://brave.com/privacy-updates/35-block-recall/); [Engadget](https://engadget.com/ai/brave-and-adguard-now-block-microsoft-recall-by-default-152601475.html)

### Inferences
- Microsoft's retreat is on the consumer surface (Copilot buttons, branding), not on the agent substrate: taskbar agents, MCP and agent workspace all advanced through 2026 while Copilot entry points were removed. The split suggests the enterprise-managed agent platform is the real bet.
- Every agentic feature is opt-in, experimental, and accompanied by Microsoft's own prompt-injection warning; trust, not capability, is the binding constraint on Windows.
- Windows is the only incumbent OS with a documented third-party agent registration surface, but the display of results inside the Microsoft 365 Copilot app indicates Microsoft keeps the shell/UI layer for itself.
- Microsoft cannot credibly offer: an OS without telemetry/ads/upsell history, a clean break from legacy Win32 attack surface, or user trust on screen-capture features after Recall.

### Gaps
- No source found for Ignite 2026 (expected mid-Nov 2026) Windows announcements; could not confirm whether MCP on Windows, agent connectors or Agent Workspace reached general availability.
- No 2026 data found on Copilot+ PC sales share, enterprise opt-out rates, or Gartner/Forrester notes specific to agentic Windows.
- Windows AI Foundry / Foundry Local 2026 specifics were not retrieved.
- Recall's official 2026 status (reworked, renamed, or unchanged) is not confirmed beyond the January anonymous-source report.

## 2. What is the status of Google's Android/ChromeOS merger for PCs ("Aluminium")?

### Takeaway
It shipped. "Aluminium" was announced at I/O in May 2026, named Googlebook OS on 21 Sep 2026, and launched in early October 2026 on premium ($899+) laptops from Acer, ASUS, Dell, HP and Lenovo, with Gemini as the built-in, sole system intelligence. Early reviews report app and Gemini reliability problems; ChromeOS continues until 2034.

### Cited Findings
- [ANNOUNCED] Google presented the Android-based desktop OS as Aluminium at I/O on 12 May 2026 (later called a codename), described as "built with AI at the core". — [Wikipedia: Googlebook OS](https://en.wikipedia.org/wiki/Googlebook_OS); [eWeek](https://www.eweek.com/news/aluminium-android-pc-os-google-job-listing-ai-core/)
- [SHIPPED] Named Googlebook OS on 21 Sep 2026 (pre-orders opened the same day); initial release listed as 4 Oct 2026 (one source gives 5 Oct for Germany). — [Wikipedia: Googlebook OS](https://en.wikipedia.org/wiki/Googlebook_OS); [Forbes, 21 Sep 2026](https://www.forbes.com/sites/barrycollins/2026/09/21/googlebook-arrives-as-the-upmarket-chromebook/)
- OEM partners: Acer, ASUS, Dell, HP, Lenovo; listed devices include Lenovo Googlebook 15, HP Googlebook 14, Asus Googlebook 14, Acer Googlebook 14 and Dell XPS Googlebook. — [Wikipedia: Googlebook](https://en.wikipedia.org/wiki/Googlebook); [Tom's Hardware](https://www.tomshardware.com/laptops/hands-on-with-googlebooks-five-models-the-new-googlebook-os-and-a-mac-style-experience-for-android-users-at-premium-prices)
- Pricing: lineup starts at $899 (Acer, described as a limited-time price), with other models around $1,099-$1,299; positioned as "the upmarket Chromebook". Google says lower-cost models come later. — [Forbes](https://www.forbes.com/sites/barrycollins/2026/09/21/googlebook-arrives-as-the-upmarket-chromebook/); [Tom's Hardware](https://www.tomshardware.com/laptops/hands-on-with-googlebooks-five-models-the-new-googlebook-os-and-a-mac-style-experience-for-android-users-at-premium-prices)
- Chips: Google cites Intel, Qualcomm and MediaTek; launch units use Intel Core Ultra Series 3 (Panther Lake) or Snapdragon X; no MediaTek unit seen yet. — [Tom's Hardware](https://www.tomshardware.com/laptops/hands-on-with-googlebooks-five-models-the-new-googlebook-os-and-a-mac-style-experience-for-android-users-at-premium-prices)
- [UNVERIFIED against Google's page] Requirements: flagship-tier processor, at least 12GB RAM, on-device Gemini Nano v3 or newer; most existing Chromebooks would not qualify for the full experience. — [tech-insider.org](https://tech-insider.org/googlebook-pre-order-september-21-price-2026/); [chromebookfixes.com](https://chromebookfixes.com/news/googlebook-aluminium-os-2026/)
- Architecture: Android stack on a native Linux kernel plus ChromeOS desktop foundations. — [XDA](https://www.xda-developers.com/googlebook-is-finally-here-aims-blends-android-chromeos-one-premium-laptop-operating-system/)
- Gemini integration: Google markets "built-in intelligence" (Gemini Intelligence), including the Magic Pointer (wiggle the cursor to invoke Gemini on what is on screen). — [Google blog](https://blog.google/products-and-platforms/devices/googlebook/googlebook-built-in-intelligence/)
- Reviews (Oct 2026): 9to5Google calls it "a post-smartphone PC, if Google can keep it" and Magic Pointer "basically the Gemini overlay on phones". TechRepublic's round-up reports problems with Android apps, account switching, phone integration and Gemini; The Guardian found Gemini refusing image requests or failing to add calendar events via Magic Pointer; PCMag found that asking Gemini to install an app returned a Play Store link instead of doing it. — [9to5Google, 12 Oct 2026](https://9to5google.com/2026/10/12/googlebook-os-review/); [TechRepublic](https://www.techrepublic.com/article/news-googlebook-os-review-app-gemini-problems/)
- ChromeOS transition: Google's enterprise/education support page reportedly says ChromeOS support ends mid-2034 with transition to Googlebook OS; existing devices keep updates; migration eligibility not announced; a new licensing structure is expected for enterprise migration. Chromebooks continue to be sold. — [BigGo Finance](https://finance.biggo.com/news/bd0cf545-6022-4e4e-9edc-ae6a4fe14d58); [nokiamob.net](https://nokiamob.net/2026/09/23/googlebook-vs-chromebook-everything-you-need-to-know-about-the-new-os/)
- Earlier conflicting signal: a Japanese report on court documents suggested 2026 for trusted testers and general availability later; this was superseded by the October launch. — [helentech.jp](https://helentech.jp/?p=82961)
- The Verge anticipated the launch "may be messy and controversial". — [The Verge (via scour)](https://scour.ing/@mmasnick/p/https://www.theverge.com/tech/869659/aluminium-why-googles-android-for-pc-launch-may-be-messy-and-controversial)

### Inferences
- Google's agentic PC is Gemini-only and tied to a Google account and Play ecosystem; there is no reported option to change the system model.
- The launch-day agent is shallow: reviewers show it deflecting an OS-level task (install an app) to a link. Capability on the desktop lags the marketing.
- Premium pricing and 12GB/flagship-chip floors leave the low-cost, education and existing-hardware segments unserved for now.
- The 2034 ChromeOS horizon plus a new licence means enterprises and schools face a forced migration decision with unclear cost.

### Gaps
- Hardware requirements and the 2034 date come from secondary sources; Google's own pages were not read.
- No sales or market-share data for Googlebooks was found.
- No detail found on Googlebook OS support for MCP, third-party agents, or desktop Linux/Windows app compatibility.

## 3. What has Apple shipped for agentic features in macOS?

### Takeaway
Apple shipped its AI "do-over" in macOS 27 "Golden Gate" (announced WWDC, 8 Jun 2026; released fall 2026): Siri AI, built on Gemini-based models blended with Apple's own, lives in Spotlight on the Mac and acts in apps through App Intents. Third-party model hooks exist in the code but are gated by a private Apple entitlement; only the ChatGPT extension is user-facing.

### Cited Findings
- [ANNOUNCED 8 Jun 2026] macOS 27 "Golden Gate" introduced Siri AI; on the Mac it lives in Spotlight; there is a standalone Siri app with chatbot-style interface and conversation history synced by iCloud; Visual Intelligence gains a Mac keyboard shortcut. — [Tom's Guide](https://www.tomsguide.com/computing/macos/macos-27); [Six Colors](https://sixcolors.com/post/2026/06/wwdc-2026-apples-ai-overhaul-leads-the-changes-for-this-years-software-updates/)
- Siri AI runs on Apple foundation models blended with Google Gemini, across on-device and Private Cloud Compute, in what TNW calls a "three-tier privacy stack"; model licensed from Google under a multi-year deal. — [The Next Web](https://thenextweb.com/news/apple-wwdc-2026-siri-ai-gemini-ios-27); [mer.vin](https://mer.vin/2026/06/apple-wwdc26-siri-ai-and-gemini-backed-foundation-models-on-device-and-private-cloud-compute/)
- [UNVERIFIED] A 1.2-trillion-parameter Gemini model figure appears in one live blog only. — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/4513/apple-wwdc-2026-siri-gemini-ios-27-live)
- Apple's developer page says Siri now connects to more of what people do in an app through the App Intents framework; third-party apps gain Siri control only when developers adopt it. — [Apple Developer](https://developer.apple.com/macos/whats-new/); [Elephas](https://elephas.app/resources/macos-27-siri-apps)
- [REPORTED] macOS 27 contains private hooks: a Model Delegation API in App Intents ("Siri Extensions") that let Claude appear in Siri's "Ask..." menu, and an inference-provider mechanism that lets an app replace Siri AI's server model (demonstrated with Claude and a GPT model). Both need a private entitlement Apple has not granted; in the release candidate only the built-in ChatGPT extension is shown. — [X / pdfu](https://x.com/itspdfu/status/2099122424209916015); [MacRumors Forums](https://forums.macrumors.com/threads/apples-rumored-siri-extensions-quietly-shipped-in-macos-27-i-got-ask-claude-working.2486206/); [Yahoo Tech](https://tech.yahoo.com/ai/apple-intelligence/articles/ios-27-macos-27-let-184649060.html)
- [UNVERIFIED, 5 Nov 2026] macOS 27.3 public beta reportedly adds Markdown-based "skills" (SKILL.md) for Siri AI and Safari vertical tabs. — [TechTimes](https://www.techtimes.com/articles/330110/20261105/macos-golden-gate-273-public-beta-siri-ai-gains-markdown-skills-safari-vertical-tabs.htm)
- Apple has sued OpenAI over alleged trade secrets related to its hardware and sought an injunction; OpenAI denies the claims. — [gate.com news](https://www.gate.com/en-us/news/detail/openai-develops-home-smart-speaker-plans-2027-market-launch-amid-apple-17807846)

### Inferences
- Apple's agent model is "app-declared actions" (App Intents), not free-form computer use: safer, but coverage depends on each developer and Apple decides what the assistant may do.
- Model choice on the Mac is Apple's decision, not the user's: the swap mechanism exists but is locked behind an entitlement. Apple is technically model-pluggable and commercially closed.
- Apple will not offer its agent layer on non-Apple hardware, and depends on a direct competitor (Google) for the core model.

### Gaps
- Exact macOS 27 public release date and Mac hardware requirements for Siri AI not confirmed.
- No reliable source found on whether macOS exposes MCP at the system level.
- Financial terms of the Apple-Google deal not verified in these sources.
- No independent reviews of Siri AI's agentic reliability on the Mac were retrieved.

## 4. What are OpenAI, Anthropic, Perplexity and others doing at the OS/device/browser layer?

### Takeaway
None of the labs has shipped a PC operating system. They are colonising the layer above it: OpenAI consolidated ChatGPT, Codex and the Atlas browser into one desktop "superapp" (Atlas standalone shut down 9 Aug 2026) and delayed its Jony Ive device to 2027; Anthropic ships Cowork and computer use on macOS and Windows; Perplexity ships Comet and a "Personal Computer" agent whose press framing is "replace the desktop OS".

### Cited Findings

**OpenAI**
- [SHIPPED 21 Oct 2025] ChatGPT Atlas browser launched on macOS only, with agent mode for Plus/Pro/Business; Windows was promised and never shipped. — [OpenAI](https://openai.com/blog/introducing-chatgpt-atlas); [TechCrunch](https://techcrunch.com/2025/10/21/openai-launches-an-ai-powered-browser-chatgpt-atlas); [Wikipedia: ChatGPT Atlas](https://en.wikipedia.org/wiki/ChatGPT_Atlas)
- [REPORTED 20 Mar 2026] WSJ: OpenAI planned to merge ChatGPT, Codex and Atlas into a single desktop "superapp". — [9to5Mac](https://9to5mac.com/2026/03/20/openai-is-building-a-desktop-superapp-for-macos/); [TechSpot](https://www.techspot.com/news/111758-openai-building-desktop-superapp-combines-chatgpt-atlas-codex.html)
- [SHIPPED] Codex merged into the ChatGPT desktop app on 9 Jul 2026; the app covers Chat, "ChatGPT Work" (general agent mode) and Codex on macOS and Windows; Atlas shut down on 9 Aug 2026, replaced by the app's built-in browser. — [Wikipedia: OpenAI Codex](https://en.wikipedia.org/wiki/OpenAI_Codex_(AI_agent)); [Wikipedia: ChatGPT Atlas](https://en.wikipedia.org/wiki/ChatGPT_Atlas); [implicator.ai](https://www.implicator.ai/openai-folds-codex-into-chatgpt-as-atlas-gets-august-9-deprecation-target/)
- Device: OpenAI bought Jony Ive's io for about $6.5bn in 2025; in Jan 2026 Chris Lehane said a debut was targeted for late 2026; a court filing (iyO trademark case, reported Feb 2026) says the first device will not ship before end of Feb 2027 and the "io" name is dropped. — [Axios, 19 Jan 2026](https://axios.com/2026/01/19/openai-device-2026-lehane-jony-ive); [MacRumors, 10 Feb 2026](https://www.macrumors.com/2026/02/10/OPENAIS-JONY-IVE-DESIGNED-DEVICE-DELAYED-TO-2027/)
- [REPORTED] First device is a screenless smart speaker with a camera, a "humanlike AI companion" for the home, $200-$400 range discussed; other devices are early-stage and may be cancelled; a smartphone is also reported among planned devices. — [MacRumors, 20 Feb 2026](https://www.macrumors.com/2026/02/20/jony-ive-openai-smart-speaker-2027/); [MacRumors, 28 Jul 2026](https://www.macrumors.com/2026/07/28/openai-first-devices/); [The Decoder](https://the-decoder.com/openai-is-building-a-200-to-300-smart-speaker-that-tells-you-when-to-go-to-bed/)
- [REPORTED] A view cited inside OpenAI's hardware effort: controlling both OS and hardware is the only way to deliver a comprehensive agent service. — [MacRumors, 28 Jul 2026](https://www.macrumors.com/2026/07/28/openai-first-devices/)

**Anthropic**
- [SHIPPED, research preview] Computer use in Claude Cowork and Claude Code lets Claude control the Mac or Windows desktop; macOS (Apple Silicon) first, Windows (x64) about a week later (one source dates Windows to 3 Apr 2026). Screen control is a fallback when no connector exists; the machine must be awake with Claude Desktop open; "Dispatch" lets users assign tasks from a phone. — [The Decoder](https://the-decoder.com/claude-code-and-cowork-now-let-anthropics-ai-take-control-of-your-mac-or-windows-desktop/); [Thurrott](https://www.thurrott.com/?p=334498); [heise](https://heise.de/-11222416)
- [SHIPPED] Cowork opened to all paid plans on macOS and Windows with enterprise controls. — [eWeek](https://www.eweek.com/de/news/claude-cowork-general-availability-enterprise-controls/)

**Perplexity**
- [SHIPPED] Comet browser on macOS and Windows; Comet Enterprise adds admin controls, MDM deployment and a no-training data policy. — [TechRepublic](https://www.techrepublic.com/article/news-perplexity-ai-powered-comet-browser/); [Perplexity Help](https://intercom.help/perplexity-ai/en/articles/12781449-comet-for-enterprise); [CIO Dive](https://www.ciodive.com/news/perplexity-enterprise-ai-browser-tools/814609/)
- [SHIPPED 28 Jul 2026] "Personal Computer" agent for Windows, working across local files, Microsoft 365 and the web, orchestrating 20+ models; limited to Max and Enterprise Max (from $200/month). Press headline: "Perplexity's 'Computer' wants to replace the desktop OS". — [Perplexity blog](https://hub-prod.perplexity.ai/hub/blog/personal-computer-on-windows); [heise](https://heise.de/-11318968); [AI Magazine](https://aimagazine.com/news/perplexitys-computer-wants-to-replace-the-desktop-os)
- Perplexity APIs power Samsung Browser's Browsing Assist on Galaxy devices and Windows PCs. — [Perplexity blog](https://hub-prod.perplexity.ai/hub/blog/perplexity-apis-power-ai-browsing-on-samsung-devices)

**Reaction to lab products**
- [Dec 2025] Gartner advisory "Cybersecurity Must Block AI Browsers for Now" (Xu, Mirolyubov, Watts) tells CISOs to block AI browsers, naming Comet and Atlas, citing prompt injection, data exfiltration and convenience-first defaults. — [The Register](https://www.theregister.com/2025/12/08/gartner_recommends_ai_browser_ban); [CSO Online](https://www.csoonline.com/article/4102571/keep-ai-browsers-out-of-your-enterprise-warns-gartner-2.html)
- Researchers (LayerX, Aug 2025; Brave, Oct 2025) documented Comet prompt-injection flaws able to exfiltrate email and calendar data. — [ppc.land](https://ppc.land/amazon-sues-perplexity-over-covert-ai-agent-access-to-marketplace/)
- Amazon sued Perplexity (Nov 2025) for Comet's agent shopping while presenting as Chrome; preliminary injunction granted 9 Mar 2026 (N.D. Cal., Judge Chesney: access "with the Amazon user's permission but without authorization by Amazon"); Amazon's Agent Policy (effective 4 Mar 2026) requires agents to identify themselves. — [Search Engine Journal](https://www.searchenginejournal.com/amazon-wins-preliminary-injunction-against-perplexitys-comet/569256/); [Decrypt](https://decrypt.co/360629/amazon-perplexity-comet-court-order-agentic-commerce?amp=1); [ppc.land](https://ppc.land/court-blocks-perplexitys-comet-browser-from-amazons-accounts/)

### Inferences
- The labs converge on one pattern: a desktop app that bundles chat, a general work agent, a coding agent and a browser, running as a guest on Windows/macOS. They depend on the host OS for permissions, sandboxing and distribution, and on screen-scraping where no connector exists.
- Guest status is fragile: Microsoft and Apple control the accessibility/automation APIs and the default assistant slots these apps need.
- OpenAI's hardware is not a PC and is at least 2027; no lab has announced a PC OS. The "OS" ambition is real but unfilled.
- Legal precedent (Amazon v. Perplexity) shows user consent alone may not authorise an agent on third-party services; agents need to identify themselves. An OS that provides agent identity natively would address this.
- Best agent capability sits behind $200/month tiers, leaving price-sensitive users and regions underserved.

### Gaps
- OpenAI's superapp details (plans, computer-use scope on Windows) come from secondary sources; no OpenAI primary page was read.
- A reported Ninth Circuit vacatur of the Amazon injunction (Aug 2026) and an amended complaint (Sep 2026) could not be confirmed.
- No reliable source found on any OpenAI-authored operating system or on Altman statements about one.
- Other players (Opera Neon, The Browser Company/Dia, Samsung, Meta, Amazon, xAI, Chinese vendors such as Huawei HarmonyOS PC) were not researched.

## 5. Are model providers tying OS-layer products to their own models and clouds, or is there a model-neutral platform?

### Takeaway
Tying is the norm. Google (Gemini), OpenAI (GPT) and Anthropic (Claude) run their OS-layer products on their own models; Apple chooses the model for the user (Gemini core, ChatGPT extension) and locks the swap hooks; Microsoft is the most open at the agent-registration level but keeps the shell. Perplexity is the only named multi-model player, and it is an app on someone else's OS. No model-neutral PC operating system from an incumbent or lab was found.

### Cited Findings
- Googlebook OS ships with Gemini Intelligence as the built-in system assistant and requires on-device Gemini Nano. — [Google blog](https://blog.google/products-and-platforms/devices/googlebook/googlebook-built-in-intelligence/); [tech-insider.org](https://tech-insider.org/googlebook-pre-order-september-21-price-2026/)
- macOS 27 can technically route Siri AI to third-party models, but the entitlement is private and ungranted; only ChatGPT is exposed. — [MacRumors Forums](https://forums.macrumors.com/threads/you-can-swap-siris-model-in-macos-27-heres-siri-ai-running-on-gpt-5-6.2487099/); [Yahoo Tech](https://tech.yahoo.com/ai/apple-intelligence/articles/ios-27-macos-27-let-184649060.html)
- Windows lets third-party agents (Claude, Manus) register on the taskbar, with output shown in the Microsoft 365 Copilot app. — [Wccftech](https://wccftech.com/microsoft-continues-with-its-plan-to-bring-ai-agents-to-windows-11/)
- Microsoft brought Anthropic models onto Azure at Ignite 2025. — [Futurum](https://futurumgroup.com/insights/microsoft-ignite-2025-ai-agent-365-anthropic-on-azure-security-advances/)
- Perplexity's Personal Computer and Computer for Enterprise orchestrate "20 frontier models". — [CIO Dive](https://www.ciodive.com/news/perplexity-enterprise-ai-browser-tools/814609/); [heise](https://heise.de/-11318968)
- Analyst commentary (Sep 2026): model-layer lock-in is fading, and lock-in has moved to the "harness" (context, memory, definitions, runtime); "model-agnostic and harness-agnostic are different promises". — [Kai Waehner, 1 Sep 2026](https://www.kai-waehner.de/blog/2026/09/01/the-ai-agent-harness-where-vendor-lock-in-went-after-the-model-became-swappable/)
- A similar argument places lock-in in the context layer and the control plane above the model. — [Tartan](https://www.tartanhq.com/blog/model-agnostic-ai-os-context-control-lock-in)

### Inferences
- The open slot is a PC OS where the user, not the vendor, picks the model (cloud or local) and owns the context/memory in a portable format. No incumbent has a commercial reason to offer it: each monetises the model, the cloud, or the default-assistant slot.
- Even "open" Windows keeps identity, policy and UI in Microsoft's stack (Entra, Intune, Agent 365, M365 Copilot app), so neutrality there is partial.
- User-owned, portable context is the differentiator the harness lock-in analysis points to.

### Gaps
- Could not confirm from primary sources whether Copilot on Windows lets users choose non-OpenAI models at the OS level.
- "Agentic OS" search results are dominated by enterprise orchestration vendors (Lyzr and similar) using the term loosely; no credible model-neutral desktop OS vendor surfaced in this scope (Linux-based or startup efforts fall to other researchers).

## 6. What standards have emerged for agent-to-software interaction, and who controls them?

### Takeaway
The protocol layer consolidated under the Linux Foundation's Agentic AI Foundation: MCP (agent-to-tool), A2A (agent-to-agent), AGENTS.md, goose and agentgateway. Governance is neutral on paper, with the labs and hyperscalers as the founding and funding members. On the OS side, each vendor keeps a proprietary action layer (Apple App Intents, Windows agent connectors and shell APIs).

### Cited Findings
- [9 Dec 2025] The Linux Foundation announced the AAIF, co-founded by Anthropic, Block and OpenAI, with founding projects MCP (Anthropic), goose (Block) and AGENTS.md (OpenAI). — [AAIF press release](https://aaif.io/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation-aaif-anchored-by-new-project-contributions-including-model-context-protocol-mcp-goose-and-agents-md/); [Techzine](https://www.techzine.eu/news/infrastructure/137131/newly-launched-agentic-ai-foundation-to-take-charge-of-mcps-future)
- Google donated A2A to the Linux Foundation on 23 Jun 2025; on 17 Aug 2026 A2A became an AAIF hosted project (some outlets give 20 Aug for the formal transfer), the fifth alongside MCP, goose, AGENTS.md and agentgateway. Projects keep their own maintainers and technical direction. — [Axios, 17 Aug 2026](https://axios.com/2026/08/17/a2a-agentic-ai-foundation-open-ai-standards); [AAIF blog](https://aaif.io/blog/a2a-joins-aaif); [Techzine](https://www.techzine.eu/news/devops/143659/google-transfers-a2a-to-the-agentic-ai-foundation/)
- AAIF executive director is Mazin Gilbert; CTO Manik Surtani cited A2A's 150+ partner organisations. — [AAIF blog](https://aaif.io/blog/a2a-joins-aaif); [AI Magazine](https://aimagazine.com/news/why-did-googles-a2a-join-the-agentic-ai-foundation)
- Windows supports MCP natively (public preview Nov 2025) with an OS registry of connectors; built-in MCP servers for File Explorer and Settings. — [Windows Developer Blog](https://blogs.windows.com/windowsdeveloper/2025/11/18/ignite-2025-furthering-windows-as-the-premier-platform-for-developers-governed-by-security)
- Apple's agent-to-app interface is the proprietary App Intents framework. — [Apple Developer](https://developer.apple.com/macos/whats-new/)
- Amazon's Agent Policy (4 Mar 2026) requires automated agents to identify themselves, a de facto rule set by a platform owner, not a standards body. — [ppc.land](https://ppc.land/court-blocks-perplexitys-comet-browser-from-amazons-accounts/)

### Inferences
- MCP is now safe to build on: it is vendor-neutral in governance and supported by Microsoft at OS level. A new OS can adopt MCP/A2A without licensing risk and inherit the existing connector ecosystem.
- Standards cover the wire protocol, not trust: agent identity, authorisation by third-party services, and permission UX remain unstandardised and are being settled by platform policies and courts.
- Apple is the outlier on protocols (App Intents first), which fragments developer effort and favours whoever offers a single open action layer.

### Gaps
- AAIF membership tiers and voting structure were not retrieved from the primary site.
- No confirmation of MCP support at system level in macOS 27 or Googlebook OS.
- Status of other efforts (W3C/IETF agent identity work, Microsoft NLWeb, AP2/agent payments) not researched.
