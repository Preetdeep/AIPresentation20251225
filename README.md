
Every presentation is made at least 5 times. The first one? All AI tools handle it fine. The other 4 are where you find out what you're actually working with.

I ran a structured experiment: 5 platforms, 14 presentations, 153 slides. Three scenarios — a policy memo, a data-heavy QBR, and a branded deck. Here's what I found.

**Content accuracy is no longer the differentiator.** Claude, Gemini, Copilot, ChatGPT, Perplexity — all got every fact right. Every time. Stop benchmarking on this.

**Charts exposed the real gap.** Only Claude created actual editable charts from PDF source data. Every other tool either refused, ignored the requirement, or pasted a static image. For any deck that will be touched by a second pair of hands, that matters.

**Branding failed universally.** Best result across all tools was 40% compliance (Gemini). No tool got typography right. Brand-compliant AI presentations don't exist yet without a human finishing pass.

**The finding that stayed with me:** Gemini produced the most visually polished deck in the complex scenario — and it wasn't using my document. It generated its own content. The slides looked authoritative. They just weren't mine. That's not a formatting problem. That's a trust problem.

**Simple guide:**
- **Data + charts** → Claude
- **Tables / Microsoft ecosystem** → Copilot
- **Visual richness** → Gemini (verify your content is actually in there)
- **Fast first draft** → Perplexity
- **Rough draft to rebuild** → ChatGPT

Full practitioner study on SSRN — link in comments.

Where's your biggest AI presentation friction? First slide or fifth?

---
*#AITools #FutureOfWork #Presentations #PractitionerResearch*

---
---

## Infographic Generation Prompt
### For AI image/design tools (Gemini Canvas, Imagen, or similar)

```
Create a professional infographic titled:
"Which AI Tool for Which Presentation?" 
Subtitle: "A 5-Stage Lifecycle Framework — Dr Preet Deep Singh, 2026"

LAYOUT: Vertical scroll format, clean white background, dark navy (#1B2A4A) headers, accent color orange (#FF6B35).

SECTION 1 — Header strip:
"Every presentation is made 5 times. The first one doesn't matter. The other 4 reveal which AI you should be using."

SECTION 2 — The 5 Stages (horizontal timeline with icons):
Stage 1: First Draft → Stage 2: Data & Charts → Stage 3: Branding → Stage 4: Format Conversion → Stage 5: Iteration

SECTION 3 — Decision Matrix (5-column table):
Columns: Tool | Charts | Tables | Branding | Iteration Cost
Row 1: Claude | ✅ Editable | ❌ | Not tested | 2 prompts
Row 2: Copilot | ❌ (honest) | ✅ Best | Not tested | 2 prompts
Row 3: Gemini | Static only | Partial | 40% (best) | 3+ prompts ⚠️
Row 4: Perplexity | ❌ | ✅ Simple | 35% | 1 prompt
Row 5: ChatGPT | ❌ | ❌ | 0→35% | 2–3 prompts

SECTION 4 — Key Findings (3 callout boxes):
Box 1 (green checkmark): "Content accuracy: 100% across ALL tools. Table stakes."
Box 2 (orange warning): "Editable charts: Only Claude. Every other tool fails or refuses."
Box 3 (red alert): "Branding: No tool passes. Maximum 40% compliance. Always needs human finishing."

SECTION 5 — Gemini Warning Card (subtle red border):
"⚠️ Source Fidelity Risk: Gemini may generate its own content instead of rendering yours. Verify slide-by-slide before distributing."

SECTION 6 — Footer:
"Full study: SSRN Working Paper, February 2026 | Dr Preet Deep Singh"

STYLE: Data journalism aesthetic. No clipart. Clean typography (sans-serif). Grid-based layout. Professional enough for LinkedIn, scannable on mobile.


We are trying to evaluate how well each of the tools can make a presentation based on 
1. Simple Document
2. Complex Document with a logo and inbuilt chart
3. Branding guidelines

Tools:
1. Gemini
2. Perplexity
3. Claude
4. ChatGPT
5. CoPilot

## Files in this repository
Each deck or PDF is one tool's output for one scenario. File names follow `<Scenario><Tool>`.

| Scenario | Input document | Outputs |
|---|---|---|
| Simple policy memo | `test_doc_simple.pdf` | `SimpleChatGPT5.2.pptx`, `SimpleClaudeOpus4.5.pptx`, `SimpleCopilot.pdf`, `SimpleGeminiThinking3.pdf`, `SimplePerplexity.pptx` |
| Complex, data-heavy QBR with a logo and charts | `test_doc_complex.pdf`, `BMLogo.svg`, `BM Logo Horizontal 2 Margin.png` | `ComplexClaudeOpus4.5.pptx`, `ComplexClaudeopus4.5Charts.pptx`, `ComplexCopilot1.pptx`, `ComplexCopilotLogo.pptx`, `ComplexGPT4.2Logo.pptx`, `ComplexGeminiNoLogo.pptx`, `ComplexPerplexityLogo.pptx` |
| Branded deck to a brand guide | `Slack-Brand-Guidelines.pdf` | `BrandingChatGPTFail.pptx`, `BrandingChatGPTv2HeadingColor.pptx`, `BrandingCopilot.pdf`, `BrandingGemini3Thinking.pptx`, `BrandingPerplexity.pptx` |

`AboutThis` holds the prompt used for the summary infographic.

