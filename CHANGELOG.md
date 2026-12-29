# Genesis AIOS changelog

**Aeon · Stage 137 · 30 December 2026**

Genesis began as Aeon, the name now used for its first release. This public log covers every numbered stage from the first kernel build to the Nyx experiment dashboard. Stage numbers track development milestones. Each entry summarises the work at that stage. Hardware checks are called out where recorded.

[Latest changes](#overnight-testing-and-desktop-tools) · [First hardware boot](#desktop-and-first-hardware-boot) · [Start at Stage 000](#kernel-and-local-intelligence)

## Overnight testing and desktop tools

| Stage | Area | What changed |
| ---: | --- | --- |
| 137 | Experiments | Added Experiments to Nyx Intelligence. It compares measurements and lets users approve, defer or reject proposals. Approval records a decision only. The physical installation matched the QEMU build, and the first live check found no recorded runs. |
| 136 | Genesis Home | Added an optional browser simulation with 20 virtual devices. Tested both enabled and disabled configurations in QEMU and verified the enabled installation on physical hardware. |
| 135 | Proton Pass | Added the Proton Pass desktop launcher. The desktop app opened in QEMU and the physical installation passed verification. Browser autofill remained blocked. |
| 134 | Focus tasks | Added an editable local to-do list to the Focus workspace, with Voice actions to add, complete and remove tasks. Tested persistence across a VM restart and verified the installed files. |
| 133 | Nightly VM queue | Ranked proposals and merged duplicates. The overnight lab allows two attempts per day, one VM at a time. Controlled QEMU tests passed and the queue was installed on physical hardware. |
| 132 | Boot comparisons | Nyx automatically compared two groups of three boots on physical hardware. All six showed warnings, so the comparison established recurrence without identifying a cause. |
| 131 | Follow-up questions | Added a follow-up question for findings that still qualify after six hours. A manually requeued question received a reply on physical hardware. |
| 130 | Credentials | Gave Nyx a protected credential service independent of the desktop keyring. Verified the installation after reboot and recorded an early network warning. |

## Voice, Guardian and messaging

| Stage | Area | What changed |
| ---: | --- | --- |
| 129 | WhatsApp | Restricted WhatsApp sleep replies to individual chats, with up to four replies per person. Offline tests and sign-in on physical hardware passed. Overnight delivery remained a separate check. |
| 128 | Telegram | Limited Telegram sleep replies to one selected group and added local follow-ups. Offline QEMU tests passed and the installed files matched the build. |
| 127 | Messaging | Added voice-controlled messaging and private sleep replies. Tested synthetic conversations offline in QEMU. |
| 126 | Investigations | Nyx began investigating recurring Guardian warnings locally and proposing verification steps. QEMU and the first detailed hardware boot passed. |
| 125 | Warning history | Added warning descriptions, recovery history and recurrence to reports. Introduced checks for missing change records. Verified in QEMU and on physical hardware. |
| 124 | Guardian alerts | Connected Guardian notifications to Nyx. On physical hardware, all four test notices arrived and Guardian skipped the absent serial hardware. |
| 123 | Supervision | Added private queue supervision, stale data checks and scheduled reporting. |
| 122 | Worker status | Added worker status, fault notifications and validation feedback. |
| 121 | Notes | Fixed opening newly created empty notes. |
| 120 | Screen capture | Refined screenshot authorisation, decoding and map presentation. |
| 119 | Maps | Added single-shot desktop capture, 256 KiB image transfers and interactive maps. |
| 118 | Launcher | Updated launcher and microphone visuals. |
| 117 | Voice waveform | Introduced the speaker-responsive Voice waveform. |

## Learning and review

| Stage | Area | What changed |
| ---: | --- | --- |
| 116 | Planned | Proposed comparing a wider range of changes after testing the initial learning loop. |
| 115 | Planned | Outlined review before deployment, rollback and feedback from physical hardware. |
| 114 | Planned | Outlined morning reports. Stage 123 later added scheduled reporting. |
| 113 | Worker recovery | Improved worker network recovery, item isolation and review acknowledgement. |
| 112 | Self-knowledge | Updated self-knowledge about the feedback loop. |
| 111 | Transfer integrity | Raised the transfer cap and corrected file reconstruction checks. |
| 110 | Notes | Added New note in Files and revised Ask Gen receipt handling. |
| 109 | Rescheduled | Moved the deployment review plan to Stage 115. No separate release appears in the project history. |
| 108 | Rescheduled | Moved the morning report plan to Stage 114. No separate release appears in the project history. |
| 107 | Comparisons | Tested matched comparisons of learning candidates. |
| 106 | Nightly review | Added nightly review and access to dialogue evidence. |
| 105 | GPT replies | Introduced the budgeted automatic GPT worker. |
| 104 | Local model | Moved local inference to Qwen3 8B. |
| 103 | Question quotas | Revised Nyx question quotas. |
| 102 | Readability | Improved Nyx dashboard controls and report readability. |
| 101 | Applications | Refined the Applications window. |
| 100 | Nyx Intelligence | Added Nyx Intelligence in Applications. |
| 099 | Evolution Reports | Introduced daily and on-demand Evolution Reports. |
| 098 | Dialogue | Let Nyx ask questions and receive replies, with pause controls, expiry and usage tracking. |
| 097 | Lessons | Added reviewable task lessons with exact-match recall. |
| 096 | Contextual recall | Added scoped contextual recall with reviewed Nyx evidence. |
| 095 | Task controls | Restored missing lifecycle controls and fixed stale tool-search fields. |
| 094 | Task history | Recorded task outcomes and limited recall to the relevant scope. |

## Connected tools and media

| Stage | Area | What changed |
| ---: | --- | --- |
| 093 | Private uploads | Queued private snapshots without browser or microphone actions. |
| 092 | Voice isolation | Isolated Ask Gen from Voice controls. |
| 091 | Voice reset | Added a manual Voice standby reset. |
| 090 | YouTube | Added YouTube playback and downloads via Neural Pathway. |
| 089 | Image handoff | Refined Ask Gen image handoff. |
| 088 | Guardian | Added Guardian Voice recovery. |
| 087 | Boot timing | Made boot timing evidence available to Voice. |
| 086 | Local skills | Introduced a registry for local conversational skills. |
| 085 | Nyx model | Restored a pinned Nyx model and checked coexistence with Voice. |
| 084 | Voice shortcut | Added the global `Alt+Space` shortcut for Voice. |
| 083 | Download worker | Separated the background image download worker from sign-in. |
| 082 | Image import | Accelerated generated-image import with a browser path and chunk fallback. |
| 081 | Gen Sketch | Added Gen Sketch and limits on the images sent back to the desktop. |
| 080 | Audio mixing | Mixed system output with microphone capture for recordings. |
| 079 | Screen recording | Added main-display recording and a recording indicator. |
| 078 | Transfer recovery | Added resumable Ask Gen transfers. |
| 077 | Browser isolation | Refined desktop controls and isolated browser settings from Voice. |
| 076 | Knowledge checks | Refreshed the knowledge catalogue and added its milestone check. |
| 075 | File transfer | Transferred binary files from fixed snapshots and gave Ask Gen its own queue. |
| 074 | System map | Added the live system map and application launch tool. |
| 073 | Desktop shortcuts | Added browser history, native PDF viewing and a minimise shortcut. |
| 072 | Image handoff | Improved Ask Gen handoff and redacted diagnostics. |
| 071 | Gmail sign-in | Explored native Gmail sign-in options. This stage covered preparation only. |
| 070 | Calendar sync | Refreshed calendar subscriptions directly. |

## Access and Voice reliability

| Stage | Area | What changed |
| ---: | --- | --- |
| 069 | Ask Gen | Removed a redundant Ask Gen confirmation. |
| 068 | Neural Network | Added solution lookup and renamed the settings area Neural Network. |
| 067 | Guest access | Consolidated local access under the guest account with time-limited approvals. |
| 066 | Playback | Refined input readiness checks and playback release timing. |
| 065 | Idle recovery | Tested short playback during Voice startup after idle. |
| 064 | Permissions | Added input discovery and permission rejection diagnostics. |
| 063 | Microphone warm-up | Warmed the selected ALSA input on explicit activation. |
| 062 | Startup tracing | Logged capture transitions and removed forced retries during initial capture. |
| 061 | Audio readiness | Added a private audio socket and input/output checks before Voice start. |
| 060 | Capture recovery | Recovered from brief microphone dropouts while keeping the prepared browser page open. |
| 059 | Input recovery | Retried Voice startup when an input stream closed too soon. |
| 058 | Report design | Adjusted the report backdrop. |
| 057 | Ask Gen | Introduced Ask Gen background image upload. |
| 056 | Reports | Added downloads and report presentation. |
| 055 | Desktop | Refined the desktop interface. |
| 054 | PipeWire | Traced PipeWire capture transitions. |
| 053 | Browser input | Traced browser input discovery. |
| 052 | Microphone | Bounded microphone startup retries. |
| 051 | Diagnostics | Added consented Voice diagnostics. |
| 050 | Development access | Added persistent development access and removed the old launcher workflow. |
| 049 | Standby | Kept Voice in standby until explicitly activated. |
| 048 | Update approval | Added Neural Pathway update approval. |
| 047 | Power menu | Added Restart to the power menu. |
| 046 | Voice recovery | Added Voice capture verification and stalled startup recovery. |
| 045 | Task mode | Added the confined Task shell. |
| 044 | Local Commander | Integrated Genesis Local Commander and added desktop controls for switching modes. |
| 043 | Media | Added user file management and native media controls. |
| 042 | Image search | Added public image retrieval in Task mode. |
| 041 | Connection profiles | Added encrypted connection import and Elves settings. |
| 040 | File approval | Added per-request approval for vault file creation. |
| 039 | Personal vault | Introduced an encrypted personal vault and local approval dialog. |

## Desktop and first hardware boot

| Stage | Area | What changed |
| ---: | --- | --- |
| 038 | Power | Added terminal power commands on the recovery boot path. |
| 037 | Attachments | Added assistant desktop capture and private attachments. |
| 036 | Notes | Added tabbed Notes, window controls, regional settings and dashboard connectors. |
| 035 | Browser | Refined browser tabs and navigation. |
| 034 | Native services | Improved native networking, microphone permission, keyring storage and Commander startup. |
| 033 | First hardware boot | Prepared the physical installation with Secure Boot and development tools. The first physical boot hit a kernel panic when the init process failed, prompting a separate recovery image. |
| 032 | Conversation | Kept a persistent assistant project conversation. |
| 031 | Self-knowledge | Introduced a curated self-knowledge catalogue. |
| 030 | Refresh | Made dashboard refresh event driven. |
| 029 | Daily dashboard | Built the daily dashboard on another virtual desktop. |
| 028 | Calendar | Added a clock calendar overlay and private calendar import. |
| 027 | Pointer | Refined desktop panels and pointer design. |
| 026 | Software tools | Separated the development toolkit from the browser, media player, file conversion and software management tools. |
| 025 | Window switching | Added persistent display controls, power, Bluetooth and window switching. |
| 024 | Hardware settings | Improved Control Centre layout and hardware settings. |
| 023 | Control Centre | Introduced Control Centre, conversation preferences and startup controls. |
| 022 | Panels | Refined panels and graphical preview login. |
| 021 | Voice startup | Restored bounded Voice prewarming and added desktop controls. |
| 020 | Audio input | Refined the radial menu and verified the PipeWire input path. |
| 019 | Radial menu | Added the radial application menu and dedicated microphone activation. |
| 018 | Visual design | Added Questrial, translucent panels and an overlay gallery. |
| 017 | Photos | Introduced Photos with graphical tests. |
| 016 | File manager | Expanded file management and the shared desktop theme. |
| 015 | Files | Added Genesis Files. |

## Kernel and local intelligence

| Stage | Area | What changed |
| ---: | --- | --- |
| 014 | Learning | Expanded learning from verified evidence and tested recovery. |
| 013 | Nyx | Introduced bounded local Nyx inference, the watcher and journal. |
| 012 | Evidence | Connected Guardian observations and approved task outcomes to the Brain. |
| 011 | Voice controls | Moved Voice controls into Qt and tested hidden browser recovery. |
| 010 | Adaptive Brain | Introduced the local Adaptive Brain and its SQLite evidence store. |
| 009 | Connectivity | Worked on keeping the assistant connected between sessions. |
| 008 | Voice | Added browser-based Voice and audio integration. |
| 007 | Elves | Connected the Elves bridge to local tools and scoped tasks. |
| 006 | Qt shell | Built the native Qt shell. |
| 005 | Desktop session | Set up the graphical user session. |
| 004 | Graphics | Prepared the Wayland desktop and graphics stack. |
| 003 | Connectivity | Added network management and audio connectivity checks. |
| 002 | Recovery | Added encrypted storage, snapshots, rollback and restore tests. |
| 001 | Core system | Assembled the core system and early userspace around a Rust init process. Guardian began monitoring startup and service recovery. |
| 000 | Kernel | Built a lean kernel candidate for the first hardware tests. |
