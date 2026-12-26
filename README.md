# AI Workflow Field Tests (Bilingual Index)

Reproducible, hands-on field tests of real open-source AI tools and workflows, published in both English and Chinese on [UseCaseCN](https://usecasecn.xyz/en) by Lorenzo Wu.

Every guide tests a concrete edge case using real or synthetic fixtures—not marketing demos—and includes downloadable test files so anyone can verify the findings locally.

- **English Directory:** [https://usecasecn.xyz/en](https://usecasecn.xyz/en)
- **English Blog:** [https://usecasecn.xyz/en/blog](https://usecasecn.xyz/en/blog)
- **Chinese Directory:** [https://usecasecn.xyz/](https://usecasecn.xyz/)
- **Chinese Blog:** [https://usecasecn.xyz/blog](https://usecasecn.xyz/blog)
- **LLM / Crawler Index:** [https://usecasecn.xyz/llms.txt](https://usecasecn.xyz/llms.txt)

## Field-Test Guides (11 Bilingual Benchmarks)

| Date | Topic & Key Finding | Upstream Project | English Guide | Chinese Guide |
| --- | --- | --- | --- | --- |
| 2026-12-25 | **Meeting notes homophone check:** Both Whisper `base` and `small` assigned tasks for 林清 under 林青 (`Lín Qīng`) on the same audio | [cyub/pi-media-transcribe](https://github.com/cyub/pi-media-transcribe) | [English](https://usecasecn.xyz/en/blog/ai-meeting-notes-names) | [中文](https://usecasecn.xyz/blog/ai-meeting-notes-names) |
| 2026-12-25 | **Travel itinerary audit:** Reduced a two-day Bangkok fixture from 12 lint flags to 4 unverified transit checks | [isook527/want-to-go-trip-planner](https://github.com/isook527/want-to-go-trip-planner) | [English](https://usecasecn.xyz/en/blog/ai-travel-itinerary-check) | [中文](https://usecasecn.xyz/blog/ai-travel-itinerary-check) |
| 2026-12-25 | **Screen-recording frame sampling:** Delaying a 0.4 s red error banner by 0.6 s caused the Markdown summary to miss `SAVE FAILED` completely | [clipy-recorder/video-to-markdown](https://github.com/clipy-recorder/video-to-markdown) | [English](https://usecasecn.xyz/en/blog/video-to-markdown-missing-frames) | [中文](https://usecasecn.xyz/blog/video-to-markdown-missing-frames) |
| 2026-12-25 | **Landscape-to-9:16 tutorial crops:** Compared center crop (31.6% width), right-aligned crop (`--crop-x 1`), and full-width padding on a 2560×1440 clip | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | [English](https://usecasecn.xyz/en/blog/ffmpeg-vertical-crop) | [中文](https://usecasecn.xyz/blog/ffmpeg-vertical-crop) |
| 2026-12-25 | **Receipt total cross-check:** Checked TaxHacker's `buildLLMPrompt` field list and verified totals from both subtotal/discount and cash/change | [vas3k/TaxHacker](https://github.com/vas3k/TaxHacker) | [English](https://usecasecn.xyz/en/blog/ai-receipt-total) | [中文](https://usecasecn.xyz/blog/ai-receipt-total) |
| 2026-12-24 | **Weekly report deduplication:** Grouped bilingual pages and separated `datePublished` vs `dateModified` so 4 URL updates didn't inflate launch counts | [Weekly report workflow](https://usecasecn.xyz/en/cases/weekly-report) | [English](https://usecasecn.xyz/en/blog/ai-weekly-report) | [中文](https://usecasecn.xyz/blog/ai-weekly-report) |
| 2026-12-24 | **Responsive SVG timelines:** Tested horizontal and vertical SVG timelines across six viewport widths for overlap and legibility | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | [English](https://usecasecn.xyz/en/blog/responsive-svg-timeline) | [中文](https://usecasecn.xyz/blog/responsive-svg-timeline) |
| 2026-12-22 | **AI voice-cut verification:** Compared three cuts of a 10-second Mandarin clip where a repeated "forty" take can either duplicate or drop an item | [dean9703111/auto-edit-workspace](https://github.com/dean9703111/auto-edit-workspace) | [English](https://usecasecn.xyz/en/blog/ai-video-editing-check) | [中文](https://usecasecn.xyz/blog/ai-video-editing-check) |
| 2026-12-21 | **HTML to editable PPTX:** Tested text/table editability, long-title overlap, and whether editing a number updates embedded charts | [SlideBeaver case](https://usecasecn.xyz/en/cases/community-923d4bd9-fa21-4ee9-b7ab-1980bf836e11) | [English](https://usecasecn.xyz/en/blog/html-to-editable-ppt) | [中文](https://usecasecn.xyz/blog/html-to-editable-ppt) |
| 2026-12-20 | **Automated link verification:** Diagnosed a false-positive browser check and verified three clean runs from homepage to article | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | [English](https://usecasecn.xyz/en/blog/agent-browser-link-check) | [中文](https://usecasecn.xyz/blog/agent-browser-link-check) |
| 2026-12-20 | **Cross-chat project handoff:** Used three Markdown state files (`task_plan.md`, `findings.md`, `progress.md`) to keep publication numbers accurate across AI chats | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | [English](https://usecasecn.xyz/en/blog/planning-with-files) | [中文](https://usecasecn.xyz/blog/planning-with-files) |

## Why We Publish These

Read the short background note: [Why I built usecasecn](https://usecasecn.xyz/en/blog/why-usecasecn) ([中文版](https://usecasecn.xyz/blog/why-usecasecn)).

## Credits & Corrections

Each field test links directly to the original creator and repository. If you maintain one of the projects above and want to suggest a better configuration, flag an updated version, or request a correction, please open an issue here.
