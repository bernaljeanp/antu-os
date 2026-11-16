# Technical feasibility on existing hardware: Windows apps on Linux, local AI, and lessons from past OS challengers (state as of November 2026)

> Method note for the report writer. Research date: 2026-11-16. Page fetching was blocked in this session (phoronix.com and areweanticheatyet.com did not resolve), so every finding below comes from web-search result summaries, not from reading the full primary page. Each finding is linked to the page the search attributed it to, but exact figures should be treated as "reported by" rather than verified against the original. Where the search could not tie a number to one specific page, this is stated. Items marked [OLDER] predate 2026. Items marked [LOW-AUTHORITY] come from SEO-style blogs or single-author posts.

## 1. State of Wine and Proton; which important applications still fail

### Takeaway
Games are the solved part: roughly 90% of Windows games launch through Proton, and Wine 11 (January 2026) brought NTSYNC, a finished WoW64 mode and better Wayland support. The unsolved part is unchanged in kind: kernel-level anti-cheat titles (over half of tracked anti-cheat games are broken) and mainstream productivity software (Microsoft 365 desktop, AutoCAD, most of Adobe beyond patched Photoshop) do not run reliably, so a new OS cannot promise "runs your Windows apps" without qualification.

### Cited Findings

**Wine / Proton versions and features**
- Wine 11.0 was released as stable on 13 January 2026. Headline features: NTSYNC (kernel-level emulation of Windows synchronization primitives), the completed new WoW64 architecture (32-bit apps run inside 64-bit processes, no multilib needed), and Wayland driver improvements — [GamingOnLinux, Jan 2026](https://www.gamingonlinux.com/2026/01/windows-compatibility-layer-wine-11-arrives-bringing-masses-of-improvements-to-linux/page=1); [Phoronix](https://phoronix.com/news/wine-11.0-tomorrow); [PC Gamer](https://www.pcgamer.com/hardware/gaming-on-linux-just-got-a-bump-with-new-wine-11-improvements-thatll-make-for-a-better-proton-on-steamos-too/)
- NTSYNC requires Linux kernel 6.14 or newer; older-kernel distributions do not get the gain — [hackr.io](https://hackr.io/blog/wine-11-quiet-linux-gaming-upgrade); [Admin Magazine](https://www.admin-magazine.com/News/Wine-11-Released)
- The Wayland driver in Wine 11.0 was still described as experimental in part (it gained "shaped and color-keyed windows"); Wayland work continued in development releases through Wine 11.11 (June 2026) — [desdelinux](https://blog.desdelinux.net/en/wine-11-0-launch-ntsync-wow64-wayland-vulkan/); [GamingOnLinux, Jun 2026](https://www.gamingonlinux.com/2026/06/wine-11-11-brings-more-wayland-improvements/page=1/)
- Valve added NTSYNC to a SteamOS 3.7.20 beta before Proton rebased on Wine 11; as of June 2026 Proton 11 was in beta — [PC Gamer](https://www.pcgamer.com/hardware/gaming-on-linux-just-got-a-bump-with-new-wine-11-improvements-thatll-make-for-a-better-proton-on-steamos-too/); [GamingOnLinux, Jun 2026](https://www.gamingonlinux.com/2026/06/wine-11-11-brings-more-wayland-improvements/page=1/)

**Compatibility percentages**
- About 89.7% of Windows games launch on Linux via Proton, per ProtonDB-derived data [OLDER: 2025]. "Launches" is not "flawless"; ratings below Platinum can need manual tweaks — [TweakTown](https://www.tweaktown.com/news/108542/90-of-windows-games-now-run-on-linux-just-in-time-for-steamos-to-go-mainstream/index.html); [TechRadar](https://www.techradar.com/computing/windows/new-data-shows-most-windows-games-now-work-on-linux-and-i-hope-the-same-will-soon-apply-to-anti-cheat-titles)
- 30,006 Steam titles carried a Steam Deck Verified or Playable rating on 31 August 2026 [LOW-AUTHORITY aggregator] — [commandlinux](https://commandlinux.com/statistics/proton-game-compatibility-on-linux/)
- Are We Anti-Cheat Yet tracks about 1,166 anti-cheat titles: roughly 17% Supported, 24% Running (about 41% functional), about 55% Broken. A separate snapshot dated 15 September 2026 counts 640 Broken. The two snapshots differ slightly; both are via aggregators, not the tracker itself [LOW-AUTHORITY] — [voxbooster](https://voxbooster.com/blog/linux-gaming-statistics-2026); [commandlinux](https://commandlinux.com/statistics/proton-game-compatibility-on-linux/)

**Kernel-level anti-cheat titles**
- Fortnite, Call of Duty, Battlefield 6 and Destiny 2 use anti-cheat (Easy Anti-Cheat configured without Linux support, Ricochet, Javelin) that does not support Linux — [TechRadar](https://www.techradar.com/computing/windows/new-data-shows-most-windows-games-now-work-on-linux-and-i-hope-the-same-will-soon-apply-to-anti-cheat-titles)
- Battlefield 6 requires Secure Boot and TPM 2.0 for EA's kernel-level Javelin anti-cheat; it does not run on Linux or Steam Deck even with Proton, and EA states it is not Steam Deck compatible [OLDER: Aug 2025, still the governing fact] — [TechSpot](https://www.techspot.com/news/108925-battlefield-6-anti-cheat-system-requires-secure-boot.html); [Tom's Hardware](https://www.tomshardware.com/video-games/battlefield-6s-javelin-anti-cheat-secure-boot-requirement-could-kill-its-steam-deck-support)
- Call of Duty: Black Ops 7 also requires Secure Boot and TPM 2.0 for PC anti-cheat [OLDER: 2025] — [TheSixthAxis](https://www.thesixthaxis.com/?p=462600)
- Valorant (Riot Vanguard) pioneered kernel-level anti-cheat with Secure Boot/TPM requirements; Valorant and League of Legends remain unplayable on Linux — [spilled.gg](https://spilled.gg/battlefield-6-new-anti-cheat-requires-secure-boot-tpm-launch-pc-players-getting-locked-out); [Engadget](https://www.engadget.com/gaming/pc/everything-we-know-about-valves-new-steam-machine-200458817.html)
- A single EA forum user report says a July 2026 Javelin update fails its boot-chain check when Windows is booted through GRUB/shim, i.e. it may affect dual-boot machines. Unverified, one report — [EA Forums](https://forums.ea.com/discussions/battlefield-6-technical-issues-en/bf6-secureboot-is-not-enabled-but-it-is-enabled-%e2%80%94-dual-bootgrub-is-the-cause/13568958)

**Performance versus Windows**
- PC Games Hardware compared Windows 11 with CachyOS across 10 games and 10 GPUs and reported that Proton has nearly eliminated the overhead for some games, with Linux ahead on several GPUs (2026, paywalled) — [PCGH](https://www.pcgameshardware.de/Linux-Software-26761/Specials/vs-Windows-Gaming-Performance-Grafikkarte-Benchmark-1491986/)
- Three gaming-focused Linux distributions beat Windows 11 in a Tom's Hardware-reported test using Proton — [Tom's Hardware](https://www.tomshardware.com/software/linux/three-gaming-focused-linux-operating-systems-beat-windows-11-in-gaming-benchmarks)
- TechSpot: new benchmarks show Linux gaming "nearly matching" Windows — [TechSpot](https://www.techspot.com/news/110999-new-benchmarks-show-linux-gaming-nearly-matching-windows.html)
- Counter-evidence: a secondary report of a July 2026 Phoronix Fedora KDE vs Windows 11 comparison says Linux led CPU and Blender tests but lost every gaming benchmark; and an [OLDER] Phoronix test found RTX 4090/4080 about 10% slower under Proton than Windows 11 — [windowsnews.ai](https://windowsnews.ai/article/radeon-owners-gain-ground-in-linux-gaming-but-windows-11-still-rules-for-competitive-play.439449); [Tom's Hardware](https://www.tomshardware.com/news/proton-overhead-slows-4090-4080-10-percent-on-linux)
- One third-party site claims Linux delivers 81–83% of Windows performance at 1440p/4K on an RTX 3070, attributed to Phoronix; not verified against the original [LOW-AUTHORITY] — [tech-insider.org](https://tech-insider.org/windows-vs-linux-2026/)

**Productivity applications**
- Microsoft 365 desktop: no official Linux build. In September 2026 the Bottles founder got the Microsoft 365 desktop app installing and signing in under Bottles — an early, developer-level result. CodeWeavers' CrossOver database still lists Microsoft Office 365 on Linux as "Installs, Will Not Run" — [It's FOSS](https://itsfoss.com/news/bottles-microsoft-365-early-look.md)
- Adobe: community Wine patches in early 2026 got the Creative Cloud installer working and Photoshop 2021 and 2025 installing; some patches landed in Wine-Staging 11.1 and 11.2, not all upstream as of late January 2026. Adobe supports none of this — [OMG! Ubuntu, Jan 2026](https://www.omgubuntu.co.uk/2026/01/adobe-creative-cloud-linux-wine-patches); [Phoronix, Wine-Staging 11.1](https://phoronix.com/news/wine-staging-11.1); [Phoronix, Wine-Staging 11.2](https://phoronix.com/news/wine-staging-11.2); [Phoronix, upstream progress](https://www.phoronix.com/news/Adobe-Photoshop-Upstream-Wine)
- Lightroom CC ran under Wine via a May 2026 recipe that was not updated for later Adobe releases; the author recommends Darktable as the safer choice — [StarryHope](https://www.starryhope.com/linux/adobe-lightroom-on-linux-2026/)
- AutoCAD: no Linux support, and both Wine and VMs are reported to struggle with the desktop app — [BGR](https://bgr.com/2070270/essential-windows-apps-not-on-linux/)

### Inferences
- The honest promise for games is "most of your Steam library, at roughly Windows-level frame rates on AMD/Intel graphics, slightly lower and more variable on Nvidia — except the big competitive shooters". The most-played multiplayer titles are exactly the ones excluded.
- The anti-cheat trend is moving away from Linux, not toward it: Battlefield 6 and Black Ops 7 added Secure Boot + TPM attestation in 2025. No compatibility layer can fix this; only the publishers can.
- For productivity software, Wine is a moving target against subscription apps that update continuously (Adobe recipes break between releases). A new OS cannot guarantee Office or Adobe through Wine; a VM or cloud route is the only dependable path (see section 3).
- Wine 11's best features depend on a recent kernel (6.14+), which a new OS controlling its own kernel can guarantee — an advantage over users on old LTS distributions.

### Gaps
- No source found on tax, banking, e-government or smart-card/digital-certificate software under Wine in 2026. From general knowledge (unsourced here): such software often depends on Windows drivers, browser plug-ins or kernel components and is country-specific, so it should be tested per target market rather than assumed.
- Current per-title status on areweanticheatyet.com (Fortnite, Apex, GTA Online, Rainbow Six Siege, EA FC, etc.) could not be read directly; the site was unreachable in this session.
- No confirmed stable release date for Proton 11 was found; only that it was in beta in June 2026.
- No rigorous 2026 Phoronix Windows-vs-Linux gaming article could be read directly; performance evidence above is mixed and second-hand.

## 2. What Valve did in 2025–2026 and Linux share on Steam

### Takeaway
Valve is the only actor that has moved Linux desktop share materially: Linux sits near 4% of Steam (3.95% in October 2026, with a reported peak around 5.3% in March 2026), and Valve shipped new SteamOS hardware in 2026 including an ARM device using FEX. But even Valve has not solved kernel anti-cheat or shipped official Nvidia support, and its Steam Machine slipped and launched at a high price.

### Cited Findings
- Steam Hardware & Software Survey, October 2026: Linux 3.95%, Windows 93.70%, macOS 2.35%. Valve revised September from 3.05% to 3.90%, so the real monthly change is about +0.05 points. Windows 10 still held about 21.11% of Steam systems — [Phoronix](https://phoronix.com/news/Steam-Survey-October-2026); [GamingOnLinux](https://www.gamingonlinux.com/2026/11/steam-survey-october-2026-shows-an-uptick-for-the-linux-user-share/)
- Linux exceeded 4% earlier in 2026, with an all-time high of about 5.33% in March 2026; the survey swings with respondent mix (notably language distribution), so single months are unreliable. The search attributed this to the October coverage but did not tie it to one page — [Phoronix](https://phoronix.com/news/Steam-Survey-October-2026); [Digital Citizen](https://www.digitalcitizen.life/linux-gains-steam-market-share-as-october-2026-hardware-survey-shows-major-changes/)
- Top Linux distributions on Steam in October 2026: CachyOS, SteamOS Holo, Arch Linux. About two-thirds of Linux Steam systems use AMD CPUs — [Phoronix](https://phoronix.com/news/Steam-Survey-October-2026)
- Valve announced Steam Machine, Steam Frame and a new Steam Controller in November 2025 for 2026 — [GamingOnLinux](https://www.gamingonlinux.com/2025/11/valve-reveal-the-new-steam-frame-steam-controller-and-steam-machine-with-steamos/comment_id=285529); [Boiling Steam](https://boilingsteam.com/new-steam-hardware-steam-frame-steam-machine-and-steam-controller-for-2026/)
- The hardware was delayed in February 2026 (memory-component shortage cited) and pricing was rethought; in June 2026 Valve said both devices would ship in summer 2026 and began rolling out verification programs — [Engadget](https://www.engadget.com/gaming/pc/everything-we-know-about-valves-new-steam-machine-200458817.html); [GamingOnLinux, Jun 2026](https://www.gamingonlinux.com/2026/06/steam-machine-and-steam-frame-shipping-this-summer-valve-now-rolling-out-verification-systems/page=1)
- GamingOnLinux headlined the June 2026 pricing announcement as "pricey". Figures of $950 (512 GB) and $1,070 (2 TB) appeared in a reader comment and are unverified — [GamingOnLinux, Jun 2026](https://www.gamingonlinux.com/2026/06/steam-machine-pricing-and-launch-announced-and-yes-its-pricey/comment_id=296765)
- Steam Frame is a standalone VR headset on an ARM Snapdragon chip running SteamOS; it runs x86 Windows games through FEX emulation plus Proton — Valve shipping FEX in a commercial product — [Gamers Nexus](https://gamersnexus.net/news-pre-built-pc/valve-steam-machine-desktop-steamos-steam-frame-vr-controller-ft-engineering); [Boiling Steam](https://boilingsteam.com/new-steam-hardware-steam-frame-steam-machine-and-steam-controller-for-2026/)
- Anti-cheat: Valve says compatibility will not be perfect at launch for kernel-level anti-cheat games; developers must opt in, but Valve expects stronger incentives on Steam Machine than on Deck — [Engadget](https://www.engadget.com/gaming/pc/everything-we-know-about-valves-new-steam-machine-200458817.html)
- Verified program extended to Machine and Frame; Steam Machine Verified requires at least 1080p at 30 fps — [Engadget](https://www.engadget.com/gaming/pc/everything-we-know-about-valves-new-steam-machine-200458817.html)
- SteamOS on third-party devices: only Steam Deck, Steam Machine and Lenovo Legion Go S are badged "Powered by SteamOS"; other handhelds (ROG Ally, Legion Go, MSI Claw, Ayaneo, OneXPlayer) get "enhanced" support. SteamOS 3.8 reportedly went stable on 18 June 2026; an October 2026 update added two Ayaneo handhelds — [Notebookcheck](https://www.notebookcheck.net/1423936.html); [tech-insider.org, LOW-AUTHORITY](https://tech-insider.org/steamos-3-8-third-party-handhelds-2026/)
- SteamOS can be installed on DIY desktop PCs but official graphics support is AMD-only. Valve says it is working closely with Nvidia; some GeForce generations initialize under development builds; full Nvidia support was not expected within 2026 and no date is given — [Club386](https://club386.com/valve-steamos-diy-pc-nvidia/); [Guru3D](https://guru3d.com/story/valve-advances-steamos-nvidia-support-for-future-desktop-gaming-pcs/); [Tom's Hardware](https://www.tomshardware.com/video-games/console-gaming/valve-working-on-steamos-for-general-release-company-collaborating-with-nvidia-to-ensure-compatibility-hints-at-dual-boot-capabilities-in-the-future)

### Inferences
- Valve's path took roughly eight years of Proton investment (2018 onward), its own hardware and the largest PC game store to reach about 4% of its own user base. That is the realistic upper bound on what a compatibility-layer strategy achieves without controlling a store or hardware.
- A new OS can inherit all of Valve's work for free (Proton, FEX, Gamescope, NTSYNC are open source) but also inherits its limits: anti-cheat and Nvidia.
- Nvidia is the dominant GPU among existing gaming PCs (the October survey coverage names the RTX 3060 as the top card, [Windows Report](https://windowsreport.com/?p=1514336)), so "SteamOS is AMD-only officially" is a direct warning for an OS targeting hardware people already own.

### Gaps
- Exact Steam Machine launch date, final official prices and sales figures were not confirmed from a primary source.
- No sourced 2026 news on anti-cheat vendors changing policy for Steam Machine was found.
- The 5.33% March 2026 peak and the 4.01% July 2026 figure came from search summaries without a page I could verify.

## 3. Alternatives for running Windows apps: Windows VM (WinApps/WinBoat), ReactOS, cloud PC

### Takeaway
The dependable way to run Office, Adobe and similar software on Linux is a real Windows instance (local VM or cloud), which works but brings a Windows license cost, hardware overhead and weak GPU performance. ReactOS is still alpha and irrelevant for modern software. Cloud PCs are priced and packaged for businesses.

### Cited Findings
- WinBoat (appeared September 2025) runs Windows in a Docker/KVM container and shows Windows apps as seamless Linux windows; it is MIT-licensed and was described as beta software. It needs KVM virtualization support — [GamingOnLinux, Sep 2025, OLDER](https://www.gamingonlinux.com/2025/09/winboat-is-a-new-linux-app-to-run-windows-apps-with-seamless-integration); [IT-Connect](https://www.it-connect.tech/winboat-run-windows-applications-on-linux-with-ease/)
- Licensing: WinBoat's default ISOs are trial versions; the user must supply a valid Windows license to stay within Microsoft's terms. The same applies to WinApps — [Linux Magazine, issue 313, 2026](https://www.linux-magazine.com/Issues/2026/313/WinBoat-and-WinApps); [mundobytes](https://mundobytes.com/en/How-to-use-WinBoat-on-Linux:-technical-guide--requirements--and-limitations)
- WinBoat's project positions itself for exactly the apps Wine handles badly: Office, the Adobe suite, Acrobat, Affinity Photo. A 2025 review reported Office 365 running. These are community reports, not a formal compatibility list — [GamingOnLinux, Sep 2025, OLDER](https://www.gamingonlinux.com/2025/09/winboat-is-a-new-linux-app-to-run-windows-apps-with-seamless-integration); [PCGH](https://www.pcgameshardware.de/Linux-Software-26761/News/Alle-Windows-Anwendungen-unter-Linux-nutzen-1487453/)
- Limits: not suitable for gaming or workloads needing maximum hardware performance; one guide calls integration "clunky" while others call it seamless (version-dependent). WinApps (RDP-based) suits experienced users comfortable with config files; WinBoat targets minimal setup — [mundobytes](https://mundobytes.com/en/How-to-use-WinBoat-on-Linux:-technical-guide--requirements--and-limitations); [Linux Magazine](https://www.linux-magazine.com/Issues/2026/313/WinBoat-and-WinApps)
- ReactOS 0.4.16 was released 29 August 2026 (graphical installer, unified live/install image, new ATA storage driver, 2,808 commits, 381 bugs resolved). The previous release, 0.4.15, was March 2025. It is still alpha; modern apps and recent DirectX/.NET mostly do not work — [Phoronix](https://phoronix.com/news/ReactOS-0.4.16-Released); [BetaNews](https://betanews.com/article/reactos-free-open-source-windows-alternative/); [The Register](https://www.theregister.com/a/5293694); [Korben](https://korben.info/es/reactos-clon-open-source-windows-simplifica-instalacion.html)
- Windows 365: Microsoft cut Windows 365 Business list prices by 20% effective 1 May 2026, pitching cloud PCs as cost-effective while hardware prices spike. Post-cut entry prices are reported inconsistently: $28/user/month (2 vCPU, 4 GB RAM, 128 GB) and $36 Standard in one source; $31 Basic / $41 Standard / $66 Premium in another — [The Register, Apr 2026](https://www.theregister.com/2026/04/10/microsoft_cuts_cloudy_desktop_prices/); [Computerworld](https://www.computerworld.com/article/4159190/microsoft-to-cut-windows-365-price-for-smbs.html); [ITPro](https://www.itpro.com/software/windows/microsoft-touts-cost-effective-cloud-pc-prices-for-small-businesses-as-hardware-prices-spike); [Infonaligy](https://www.infonaligy.com/blog/windows-365-cloud-pc-price-drop-replace-laptops)

### Inferences
- A VM route on "existing hardware" is constrained by RAM: a Windows 11 guest wants about 4–8 GB for itself, so an 8 GB PC cannot realistically run a Windows VM plus a local AI model plus a browser. 16 GB is the practical floor for the VM approach (inference from the cloud-PC entry tier of 4 GB RAM and local-model memory figures in section 4; no direct source measured this).
- A new OS cannot bundle Windows. Any VM-based "runs Windows apps" claim transfers a license purchase and a legal obligation to the user, and makes the product dependent on Microsoft's licensing terms.
- At roughly $28–41 per user per month, a cloud PC costs more per year than a retail Windows license costs once; it is an enterprise bridge, not a consumer answer.
- The three routes are complementary: Proton/Wine for games and simple apps, VM for Office/Adobe on 16 GB+ machines, and web versions (Microsoft 365 web, Photoshop web) for everything else.

### Gaps
- No source found on whether consumers can buy Windows 365 without a business tenant, or on the state of a Linux client for it.
- No 2026 source measuring WinBoat's RAM/CPU overhead, GPU passthrough support, or current version/maturity.
- Exact legal position of running retail/OEM Windows licenses in a VM on non-Microsoft hosts was not researched from Microsoft's license text.

## 4. Local language models on typical existing PCs

### Takeaway
On an 8 GB or 16 GB PC with integrated graphics, the realistic ceiling is a 3–9B-parameter model at 4-bit quantization running at roughly 5–25 tokens/second — adequate for summarizing, drafting, classification and simple single-step tool calls, not for reliable multi-step agents or computer use. Local models that approach frontier computer-use scores exist (27B class) but need a mid/high-range GPU that most existing PCs lack. Almost all speed figures available are from low-authority blogs.

### Cited Findings

**CPU-only / integrated graphics (all LOW-AUTHORITY unless noted)**
- 7B-class models at Q4 on CPU-only 16 GB systems: estimates range from 5–10 tok/s (Ryzen 7 / Apple M1) to 12–18 tok/s; Qwen 2.5 7B Q4_K_M at 8–12 tok/s — [bestllmfor.com](https://bestllmfor.com/meilleur-llm/cpu-only/); [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/14005/best-local-llm-2026); [localaimaster.com](https://localaimaster.com/blog/ai-models-16gb-ram)
- Qwen3 8B at Q4_K_M on a 16 GB CPU-only machine: 8–15 tok/s — [promptquorum](https://www.promptquorum.com/local-llms/fastest-local-llms-low-end-pcs)
- 8 GB RAM: Phi-4-mini (3.8B) at Q4_K_M reaches 15–25 tok/s on CPU; 1–3B models reach about 30–50 tok/s and are suggested for interactive use — [promptquorum](https://www.promptquorum.com/local-llms/fastest-local-llms-low-end-pcs); [bestllmfor.com](https://bestllmfor.com/meilleur-llm/cpu-only/)
- 16 GB RAM model picks in 2026 guides: Qwen3.5-9B (about 6 GB at Q4), Qwen3 VL 8B, Gemma 4 12B at Q4_K_M (about 7.4 GB), Qwen3 14B at Q4_K_M (about 8.5 GB) — [modelgrep](https://modelgrep.com/best-local-llm/16gb-ram); [atomic.chat](https://atomic.chat/blog/guides/best-local-llm-16gb); [frankx.ai](https://frankx.ai/blog/best-local-llm-2026)
- CPU generation speed is limited mainly by memory bandwidth, not core count — faster/dual-channel RAM matters more than more cores — [insiderllm](https://insiderllm.com/guides/cpu-only-llms-what-actually-works/)
- It's FOSS published a hands-on test of local LLMs without a GPU (content not readable here) — [It's FOSS](https://itsfoss.com/testing-local-llms-without-gpu.md)

**Mid-range GPUs**
- The most common Steam GPU and RAM configuration in October 2026 is RTX 3060 and 16 GB RAM — a useful proxy for the "mid-range gamer PC" — [Windows Report](https://windowsreport.com/?p=1514336)
- Benchmark write-ups exist for 16 GB VRAM cards under Ollama and llama.cpp (speed and context trade-offs), and for agentic tool use on an RTX 3060 and an RTX 3090 (24 models tested for agent tool calling) — figures not extracted — [glukhov.org](https://www.glukhov.org/post/2026/01/choosing-best-llm-for-ollama-on-16gb-vram-gpu/); [specpicks](https://specpicks.com/reviews/benchmarking-open-models-agentic-tool-use-rtx-3060-2026); [dev.to](https://dev.to/olivier-coreprose/i-benchmarked-24-local-llm-models-for-openclaw-agent-tool-calling-on-rtx-3090-o67)

**Tool use / agent capability of small models**
- AgentFloor (arXiv 2605.00334, May 2026): a deterministic 30-task benchmark across a six-tier tool-use ladder comparing small open-weight models with frontier models (native tool calling, temperature 0). Per-tier results not extracted — [review of the paper](https://www.themoonlight.io/de/review/agentfloor-how-far-up-the-tool-use-ladder-can-small-open-weight-models-go)
- Single-author tests: Qwen3-4B-Instruct-2507 was the best 4B tool-caller on a BFCL slice; in a Goose/MCP test a 7B function-calling model failed to drive MCP tools while a 4B model (Gemma 4 E4B reported working well) succeeded — reliability depended on the fit between the model's call format and the host, not parameter count — [tinygpt](https://tinygpt.pages.dev/docs/learn/tool-calling-frontier-parity); [AAIF blog](https://new.aaif.io/blog/can-mcp-help-a-small-local-model-shine-hands-on-with-goose)
- A June 2026 local coding-agent test found describing tools in the prompt and parsing text beat native function calling (25/25 vs 15/25); small sample, product-adjacent source — [dev.to](https://dev.to/dublecc/running-ai-coding-agents-locally-in-2026-what-actually-works-4ogl)

**Local computer-use models versus frontier**
- Qwen3.8-27B (open weights, self-hostable) was reported at 84.3 on OSWorld-Verified by a third-party blog (primary model card not verified). The prior generation Qwen3.6-27B is reported at 63.9 by Qwen and 75.6 in another vendor's table — cross-vendor numbers disagree — [wavect](https://wavect.io/blog/qwen3-8-27b-self-hosted-computer-use-agents/)
- H Company's Holo3.1 (Qwen-based) ships Q4 GGUF checkpoints aimed at local deployment on consumer hardware — [H Company](https://www.hcompany.ai/holo3.1)
- Qwen-CUA is a 397B-A17B mixture-of-experts computer-use model — not runnable on consumer PCs — [alphaXiv](https://www.alphaxiv.org/abs/2608.02352)
- Frontier reference (29 October 2026 aggregator snapshot): Qwen3.8 Max 86.1%, Claude Fable 5 85%, Claude Mythos 5 85% on OSWorld-Verified — [BenchLM](https://www.benchlm.ai/benchmarks/osworld-verified)

### Inferences
- Hardware tiers a new OS can honestly describe: (a) 8 GB, no GPU: 1–4B models, fast enough to chat, good for rewrite/summarize/classify and intent routing; (b) 16 GB, integrated graphics: 7–9B at Q4 at about 5–15 tok/s, usable assistant, basic single-tool calls, but it consumes 6–8 GB — half the machine; (c) 8–12 GB VRAM GPU (RTX 3060 class): 9–14B models at interactive speed; (d) 24 GB VRAM: 27B-class models where local computer use becomes plausible. Tier (d) is a small minority of existing PCs.
- A 27B model at Q4 needs roughly 16–18 GB of memory (inference from the 14B ≈ 8.5 GB figure above); on a CPU-only 32 GB machine it would run at low single-digit tok/s, too slow for screenshot-driven agents that need many model calls per task.
- Therefore "agentic OS on hardware you already own" implies a hybrid design: small local model for private, cheap, latency-sensitive tasks and routing; cloud frontier model for multi-step agents and computer use. Promising fully local agents on typical 2015–2025 PCs would not be supported by this evidence.
- Local-model memory competes directly with a Windows VM (section 3) on the same 16 GB machine.

### Gaps
- No rigorous, reproducible llama.cpp CPU-only benchmark for named 2015–2025 CPUs (e.g. Core i5-8250U, Ryzen 5 3500U) was found; all tok/s figures are blog estimates, mostly undated, and none cover DDR3/DDR4 single-channel laptops, which will be at or below the low end of these ranges.
- No measured figures for integrated-GPU (Vulkan) acceleration versus CPU on Intel UHD/Iris Xe or Radeon Vega.
- AgentFloor per-model results, and the RTX 3060/3090 agent benchmark numbers, were not extracted.
- No head-to-head of a sub-10B local model versus a frontier model on multi-step agent tasks was found; the gap is asserted by inference, not by a single cited benchmark.
- Model names such as Qwen3.5-9B, Gemma 4 12B and Qwen3.8-27B come from blogs; model cards on Hugging Face were not checked.

## 5. Local inference runtimes and NPU support on Linux

### Takeaway
On Linux the working path is llama.cpp (and wrappers such as Ollama and LM Studio) on CPU, or on GPU through Vulkan/CUDA/SYCL. NPU support arrived only in 2026, is vendor-specific and rough: Intel via an OpenVINO backend (preview), AMD via Lemonade/FastFlowLM (XDNA 2 only), Qualcomm experimental. For hardware without an NPU — most of the installed base — none of this matters.

### Cited Findings
- Intel OpenVINO 2026.1 (April 2026) added a preview OpenVINO backend for llama.cpp, letting GGUF models run on Intel CPU, GPU and NPU; device selected via environment variable. It is the only llama.cpp backend that reaches an NPU (Vulkan, SYCL, CUDA, Metal and CPU backends do not) — [OpenVINO blog](https://medium.com/openvino-toolkit/openvino-lands-in-llama-cpp-run-gguf-models-on-intel-cpu-gpu-and-npu-d6fca1d633e8); [elizaOS RFC](https://github.com/elizaOS/eliza/issues/7633)
- A Japanese hands-on on Ubuntu 26.04 found the prebuilt OpenVINO llama.cpp binary did not work and required building from source — [PC Watch](https://pc.watch.impress.co.jp/docs/column/ubuntu/2145455.html)
- AMD: Phoronix reported in March 2026 that Ryzen AI NPUs had "finally" become useful under Linux for LLMs, via AMD's Lemonade server and FastFlowLM, not llama.cpp. Linux NPU support requires XDNA 2 (Ryzen AI 300 series and newer); Lemonade 10.0.1 improved Linux setup — [Phoronix](https://phoronix.com/news/amd-ryzen-ai-npus-linux-llms); [Phoronix, Lemonade 10.0.1](https://www.phoronix.com/news/Lemonade-10.0.1)
- Lemonade's llama.cpp builds use Vulkan for the integrated GPU; users on Ryzen AI HX 370 report the iGPU fully loaded while the NPU stays idle under llama.cpp Vulkan — [Framework community](https://community.frame.work/t/framework-13-ryzen-ai-linux-distro-llm/69069)
- Qualcomm: the Hexagon NPU backend for llama.cpp is a work-in-progress draft / experimental, requiring a source build with the Hexagon SDK — [buildmvpfast](https://www.buildmvpfast.com/blog/npu-local-ai-development-reality-check-2026); [localaimaster](https://localaimaster.com/blog/run-llm-on-npu)

### Inferences
- For 2015–2025 x86 PCs the runtime choice is simple: ship llama.cpp with CPU and Vulkan backends (covers Intel, AMD and Nvidia GPUs with one code path), add CUDA where an Nvidia card is present. NPUs are a 2024+ hardware feature and can be treated as an optional accelerator later.
- NPUs are small-model, low-power accelerators; even where supported they do not change which model sizes are feasible — memory does.

### Gaps
- No 2026 source read on Ollama or LM Studio versions and their Linux feature parity; ONNX Runtime on Linux was not covered by any result.
- No benchmark found comparing NPU versus iGPU versus CPU tokens/second on Linux.

## 6. Computer-use agents in 2026

### Takeaway
Benchmark scores have passed the human baseline (about 85–90% on OSWorld-Verified versus 72% human), but benchmark success does not equal dependable operation of real legacy desktop apps: practitioners report slow, costly, error-compounding runs and no vendor publishes cost per verified completed task. Computer use is viable as a supervised fallback, not yet as an unattended substitute for native app compatibility.

### Cited Findings
- OSWorld-Verified: top official-leaderboard entry reported as "Intelligence-Indeed Agent" at 90.19%, above the 72.36% human baseline; a snapshot dated 7 August 2026 shows the same 90.2% leader — [Yutori leaderboard snapshot](https://yutori.com/leaderboards/osworld-verified.md); [presenc.ai](https://presenc.ai/research/osworld-computer-use-leaderboard-2026)
- Aggregator snapshot 29 October 2026 (32–37 models, not the full board): Qwen3.8 Max 86.1%, Claude Fable 5 85%, Claude Mythos 5 85% — [BenchLM](https://www.benchlm.ai/benchmarks/osworld-verified)
- June 2026 picture: Claude Mythos Preview 85.4%, Fable 5 85.0%, Opus 4.8 83.4%; headline framing "85%, up from 12% in two years" — [Crypto Briefing](https://cryptobriefing.com/computer-use-agents-85-percent-osworld-benchmark/)
- OSWorld 2.0, released 26 June 2026, uses a different protocol (binary completion at up to 500 steps plus partial credit); its numbers are not comparable with OSWorld-Verified — [Yutori OSWorld 2.0](https://yutori.com/leaderboards/osworld-2.md)
- "On the Reliability of Computer Use Agents" (arXiv 2604.17849, April 2026) attributes unreliability to execution stochasticity, task-specification ambiguity and behavioral variability — i.e. the same agent does not succeed consistently on repeated runs — [arXiv](https://arxiv.org/pdf/2604.17849v1)
- Compounding: at 95% per-step accuracy, a 50-step workflow completes correctly only about 7.7% of the time — [tianpan.co, Apr 2026](https://tianpan.co/blog/2026/04/10/computer-use-agents-when-pixels-replace-apis)
- Practitioner figures (blogs; the search did not tie each number to a single page): about 87% success on constrained web tasks versus about 20% on open-ended desktop automation; a simple ~10-step file operation costs about $0.10 and takes 30–50 seconds; one production account reports median $3.20 per task and $14 at the 95th percentile, versus $0.02 for the same task scripted in Playwright; each screenshot consumes 15,000+ tokens; the most-reported failure is click-coordinate precision — [tianpan.co](https://tianpan.co/blog/2026/04/10/computer-use-agents-when-pixels-replace-apis); [Enterprise DNA](https://enterprisedna.co/resources/blog/practitioner-anthropic-computer-use); [Unico Connect](https://unicoconnect.com/blogs/computer-use-vs-api-integration)
- Practitioner consensus is a hybrid architecture: accessibility trees/DOM where available, vision only as fallback for custom and legacy UIs — [tianpan.co](https://tianpan.co/blog/2026/04/10/computer-use-agents-when-pixels-replace-apis)
- "Cost per verified completed task, including escalation" is not published by any vendor, per one commentator — [The AI Corner](https://www.the-ai-corner.com/p/can-ai-agents-use-a-computer)
- A critique of what the human-baseline crossing actually measures — [buildmvpfast](https://www.buildmvpfast.com/blog/osworld-benchmark-ai-agents-passed-human-baseline-2026)

### Inferences
- An OS vendor has a structural advantage here that pure-vision agents lack: it controls the accessibility stack and can expose structured UI trees and native APIs to the agent, which is the approach practitioners say works. Windows apps running under Wine expose little accessibility data, so they would be the hardest case and fall back to pixels.
- The benchmark figures are for frontier cloud models (and 27B+ local ones). Combined with section 4, computer use on a typical existing PC means cloud inference, with per-task costs in cents to dollars and screenshots of the user's screen leaving the device — a privacy and pricing consideration for the product promise.
- Agents operating legacy GUIs should be promised as "assisted, reviewable automation", not as a compatibility layer.

### Gaps
- The live official OSWorld leaderboard was not read; top scores come from secondary snapshots (August and October 2026) that disagree on the leader.
- No benchmark specific to legacy Win32 applications, or to apps running under Wine, was found. OSWorld tasks are mostly Ubuntu desktop apps.
- No sourced latency comparison (agent versus human time per task) from a primary study was found.

## 7. Linux hardware support state

### Takeaway
Linux on mainstream x86 hardware is good on Intel/AMD graphics and Intel Wi-Fi, and inconsistent on the long tail: fingerprint sensors, MediaTek Wi-Fi, Nvidia hybrid-graphics laptops and battery tuning. ARM laptops (Snapdragon X) remain unsuitable as a target in 2026. Evidence found here is thin and mostly from blogs.

### Cited Findings
- Wi-Fi: Intel AX210/AX211 are described as near-bulletproof under the iwlwifi driver; MediaTek chips cause more trouble [LOW-AUTHORITY] — [StarryHope buyers guide](https://www.starryhope.com/linux/best-linux-laptops-buyers-guide/)
- Fingerprint: depends on the sensor; supported readers work through fprintd, while e.g. Goodix sensors must be checked model-by-model against libfprint [LOW-AUTHORITY] — [ceedo](https://www.ceedo.com/best-laptops-for-ubuntu/)
- Nvidia: driver series 570+ supports RTX 50 cards, but laptop hybrid graphics (PRIME switching) needs manual setup, costs battery and may need a reboot to switch; hybrid graphics is a common source of battery drain [LOW-AUTHORITY] — [StarryHope](https://www.starryhope.com/linux/best-linux-laptops-buyers-guide/)
- Battery: conflicting. One comparison reports Ubuntu 24.04 at 9.1 h versus Windows 11 Pro at 7.2 h in a simulated workday; a CHUWI Ryzen 5 6600H laptop on Ubuntu 25.10 idled at about 7.5 W and lasted just over four hours mixed use, slightly better than Windows. Both are single-device, low-authority tests — [tech-insider.org](https://tech-insider.org/windows-vs-linux-2026/); [CNX-Software via pulse.bot](https://www.pulse.bot/hardware/news/chuwi-corebook-air-plus-16-review-part-3-ubuntu-2510-on-a-mid-range-amd-ryzen-5-6600h-laptop-6240b357-3c0a-4cea-97c2-9133c1bf3d7d/)
- Analysis pieces argue the Linux desktop "still loses the mass market at the hardware layer" — [webiano](https://webiano.digital/the-linux-desktop-still-loses-the-mass-market-at-the-hardware-layer/); [HackerNoon](https://hackernoon.com/linux-won-the-server-market-why-is-its-desktop-still-a-gamble)
- LTT Labs ran a structured "year of the Linux desktop" evaluation [OLDER: June 2025] — [LTT Labs](https://www.lttlabs.com/articles/2025/06/30/is-2025-the-year-of-the-linux-desktop-part-ii)
- Secure Boot interacts with anti-cheat rather than with booting Linux: games now demand Windows Secure Boot + TPM attestation (see section 1) — [TechSpot](https://www.techspot.com/news/108925-battlefield-6-anti-cheat-system-requires-secure-boot.html)

**ARM laptops (secondary)**
- Phoronix, July 2026: the Snapdragon X Elite laptop experience is "still lackluster" on Ubuntu 26.04 LTS; the X Elite placed last in browser benchmarks and exposes no power metrics under Linux — [Phoronix](https://www.phoronix.com/review/ubuntu-2604-snapdragon-x-elite/3)
- TUXEDO cancelled its Snapdragon X Elite Linux laptop in November 2025 after the prototype missed battery-life targets, calling Qualcomm less suitable for Linux than expected [OLDER] — [Liliputing](https://liliputing.com/tuxedo-wont-sell-a-linux-laptop-with-qualcomm-snapdragon-x-after-all/); [Tom's Hardware](https://www.tomshardware.com/software/linux/snapdragon-x1-elite-linux-laptop-cancelled-due-to-performance-concerns-linux-pc-maker-says-qualcomm-is-less-suitable-for-linux-than-expected)
- Qualcomm announced a Linux developer preview for Snapdragon X2 in September 2026, with a roadmap from November 2026 to H1 2027; it does not promise equivalent support for first-generation X Elite/X Plus. Canonical targets official Ubuntu support for X2 in 2027. Linux 7.4 upstreams three X2 Elite laptops — [Qualcomm](https://www.qualcomm.com/news/onq/2026/09/snapdragon-summit-agentic-ai-pcs-linux); [Canonical](https://canonical.com/blog/ubuntu-coming-soon-to-qualcomm-snapdragon-x2-series-platforms?format=md); [Phoronix](https://phoronix.com/news/ASUS-UX3407NA-Linux-7.4)

### Inferences
- "Works on the PC you already own" must be a tested claim per model, not a blanket one. ChromeOS Flex's certified-models list (section 8) is the precedent: publish a compatibility list and a live-USB hardware check before install.
- The riskiest existing-hardware segments are Nvidia laptops with hybrid graphics and machines with non-Intel Wi-Fi or unsupported fingerprint readers.
- ARM Windows laptops should be excluded from the launch promise; x86-on-ARM via FEX is proven by Valve only on Valve's own controlled hardware.

### Gaps
- No reliable 2026 source found on HDR state (KDE/GNOME Wayland HDR, HDR in Proton games); not answered.
- No 2026 source on the Nvidia open kernel modules' maturity, Wayland-on-Nvidia status, or support cut-offs for older GeForce generations.
- No controlled multi-laptop battery comparison Linux versus Windows found.
- No data on installing over Secure Boot/BitLocker-enabled Windows machines (shim signing, BitLocker recovery) — relevant to install friction.

## 8. Lessons from past challengers and OEM economics

### Takeaway
Past challengers failed on applications and distribution far more than on technology: OEM preinstallation was locked by Microsoft's licensing incentives, and users would not adopt an OS that lacked their software. The two partial successes — ChromeOS and SteamOS — each had a captive distribution channel (schools/OEM Chromebooks; Steam and Valve hardware) and a narrowed promise. The 2025–2026 Windows 10 end-of-support window produced real but modest movement toward Linux.

### Cited Findings

**Historical challengers**
- OS/2 and BeOS: Microsoft's licensing arrangements with OEMs gave it a "huge advantage"; OEMs did not object at the time, and alternatives added friction to standardization. Accounts say Microsoft pressured OEMs not to bundle BeOS, though one account argues Microsoft did not set out specifically to destroy Be. Others blame IBM's own marketing and distribution choices for OS/2 — [The Register, OS/2 at 25](https://www.theregister.co.uk/2012/11/27/the_os_wars_os2_25years_old/?page=5); [Generation Amiga, Jun 2026](https://www.generationamiga.com/2026/06/13/how-microsoft-made-pc-makers-afraid-of-selling-non-windows-computers/); [The Register, BeOS](https://www.theregister.com/2007/01/30/forgotten_tech_beos/); [Another Boring Topic](https://anotherboringtopic.substack.com/p/the-fall-of-os2)
- BeOS did not run Windows software; without publisher support it stayed niche — a chicken-and-egg problem where developers follow users and users follow preinstalled systems — [Low End Mac](https://lowendmac.com/myturn/02/0403.html); [Test Double](https://blog.testdouble.com/posts/2023-12-04-90s-coolest-failed-operating-system/)
- Windows Phone: even with Microsoft's resources, a poorly stocked app store was at the heart of its failure — [TechRadar](https://www.techradar.com/news/phone-and-communications/mobile-phones/the-flops-near-misses-and-glorious-failures-in-the-race-to-be-the-best-smartphone-os-1325705)
- Firefox OS: phones sold poorly, the OS lagged rivals in features, and Mozilla explored Android app compatibility to stay relevant — [Liliputing](https://liliputing.com/firefox-os-developer-provides-not-brief-history-operating-system/)

**ChromeOS / ChromeOS Flex**
- ChromeOS Flex certifies only complete OEM-configured models; business enrollment requires a paid ChromeOS Enterprise or Education Upgrade per device — [Google support](https://support.google.com/chromeosflex/answer/11543105?hl=zh-Hans); [Google known issues](https://support.google.com/chromeosflex/answer/11541806)
- Flex lacks Android app support and AAA games; Thurrott's 2026 "Switcher" review concludes Flex "is probably not flexible enough" as a Windows replacement — [Thurrott, 2026](https://www.thurrott.com/mobile/chrome-os/334409/switcher-2026-chrome-os-flex-is-probably-not-flexible-enough)
- 9to5Google (April 2026) describes the "sad state of the Chromebook space" highlighting ChromeOS problems — [9to5Google](https://9to5google.com/2026/04/13/the-sad-state-of-the-chromebook-space-highlights-chrome-os-problems-video/)
- Chromebook shipments were about 22.11 million units in 2025 (Mordor Intelligence via blog); H1 2025 OEM shares: Lenovo 25.3% (3.5 M units), HP 21.5%, Acer 16.8%, Dell 13.2%, ASUS 8.4% [LOW-AUTHORITY, single blog] — [swif.ai](https://www.swif.ai/blog/aluminium-os-statistics)
- Google announced "Aluminium OS" on 12 May 2026, merging Android and ChromeOS into an AI-first desktop platform on Android 17, with first-generation "Googlebooks" reportedly starting at $999+ (attributed to Bloomberg) [LOW-AUTHORITY, single blog; verify] — [swif.ai](https://www.swif.ai/blog/aluminium-os-statistics)

**OEM economics**
- Microsoft reportedly raised Windows OEM license fees by about 7–10% from July 2026; Microsoft has not confirmed, and OEM terms are private, varying by processor class and market category. The fee is folded into the PC price and invisible to buyers — [Notebookcheck](https://www.notebookcheck.net/Microsoft-hikes-Windows-OEM-licensing-fees-PCs-could-get-even-more-expensive.1365508.0.html); [Guru3D](https://www.guru3d.com/story/microsoft-reportedly-raises-windows-oem-fees-by-up-to-10-percent/); [Windows Report](https://windowsreport.com/microsofts-windows-oem-license-hike-could-push-laptop-prices-higher/)
- In the late 2000s OEMs reportedly paid up to about $50 per Windows license in some cases [OLDER, as reported in 2026 coverage] — [Digital Citizen](https://www.digitalcitizen.life/windows-oem-licensing-fees-rise-up-to-10-as-pc-makers-prepare-more-price-increases/)

**Current Linux challengers and the Windows 10 window**
- Zorin OS 18 launched 14 October 2025, the day Windows 10 support ended: 1 million downloads in just over a month with 78% from Windows PCs; 2 million by January 2026 with about 75% from Windows 10/11 users. Developer-reported; downloads are not retained installs — [Tom's Hardware](https://www.tomshardware.com/software/linux/in-the-wake-of-windows-10-eol-over-780-000-windows-users-skip-11-for-linux-says-zorin-os-developers-distro-hits-unprecedented-1-million-downloads-in-five-weeks); [Windows Central](https://www.windowscentral.com/microsoft/windows/zorin-os-18-has-reached-2-million-downloads-with-1m-windows-defections-fueling-one-of-linuxs-biggest-growth-stories-in-2026); [TechRepublic](https://www.techrepublic.com/article/news-zorin-os-2m-downloads-windows-10-support-ends/)
- StatCounter: Windows fell below 60% of worldwide desktop share (56.55% in June 2026) with Linux at 4.39%; July 2026 showed Linux above 7% globally and 10.65% in North America — [Linuxiac](https://linuxiac.com/windows-drops-under-60-in-global-desktop-os-share-for-the-first-time-in-years/); [Linuxiac, NA](https://linuxiac.com/linux-desktop-market-share-surpasses-10-in-north-america/); [GamingOnLinux](https://www.gamingonlinux.com/2026/08/according-to-statcounter-linux-on-the-desktop-crossed-over-7-percent-globally/)
- The July jump is disputed: PCWorld argues bots masquerading as Linux inflate it; a human-traffic estimate puts Linux at about 4.5% of desktops (August–October 2026), 6.7% including bots — [PCWorld](https://www.pcworld.com/article/3204830/linux-didnt-actually-hit-10-percent-market-share-blame-bots.html); [technologychecker.io](https://technologychecker.io/blog/linux-market-share)

### Inferences
- Pattern across failures: (1) no access to OEM preinstall, so the user must install an OS themselves — a step most mainstream users never take; (2) missing key applications; (3) Microsoft's ability to respond on price or bundling. Windows Phone shows that even unlimited money does not fix the app gap once developers have settled elsewhere.
- Pattern across partial successes: ChromeOS won where the buyer (schools, IT) is not the user and the app need is a browser; SteamOS won where one store's catalogue is the whole app need and Valve subsidized compatibility for years. Both narrowed the promise instead of promising "everything Windows does".
- For a new OS, running Windows apps is the historically correct lever against the app gap (BeOS and Firefox OS lacked it; Firefox OS reached for Android compatibility too late), but compatibility that is 90% for games and unreliable for Office/Adobe leaves the mainstream productivity user unserved.
- An OEM pays Microsoft an estimated tens of dollars per unit; a free OS saves that but OEMs also weigh support costs, returns from confused buyers, and Microsoft co-marketing money. A zero-price OS has not historically been enough to win preinstallation (inference; the OEM-incentive specifics beyond the license fee are not sourced here).
- The installed base of Windows 10 machines that cannot run Windows 11 is the most reachable segment (21% of Steam still on Windows 10 in October 2026; Zorin's 2 million downloads). It is also the oldest, lowest-RAM hardware — the least capable of local AI (section 4). The "existing hardware" and "local AI" promises pull in opposite directions.
- Google's Aluminium OS (if the report is accurate) means a new entrant faces a second well-funded AI-first desktop platform besides Windows, with existing OEM relationships.

### Gaps
- No sources were found in this session for Endless OS, elementary OS, Deepin, Linspire/Lindows or the 2007–2009 netbook episode. From general knowledge, unsourced and to be verified before use: Lindows/Linspire was sold preinstalled on low-cost PCs via Walmart in the early 2000s and was sued by Microsoft over the name, settling in 2004; Linux netbooks (Asus Eee PC, 2007) initially shipped with Linux until Microsoft extended low-cost Windows XP licensing to netbooks and return rates for Linux units were reported as higher; Endless targeted emerging markets with offline content and OEM deals; elementary OS relies on pay-what-you-want downloads; Deepin's reach is tied to Chinese government/enterprise procurement (UOS).
- No sourced figures on Chromebook share of PC shipments in 2026, or on how much Google pays or charges OEMs.
- No primary source on current Windows OEM per-unit prices (they are confidential); no source on Microsoft's marketing-development funds or exclusivity terms today.
- SteamOS as a "past challenger" (the failed 2015 Steam Machines) was not sourced here; from general knowledge, the 2015 attempt failed because few games ran natively on Linux before Proton (2018) — consistent with the app-gap pattern, but unsourced in this session.
- The Aluminium OS / "Googlebook" details rest on one low-authority blog and should be confirmed.
