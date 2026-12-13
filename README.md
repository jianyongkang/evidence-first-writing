# Evidence-First Writing (证据驱动写作)

Version: 1.1.0

A unified Chinese/English writing skill for scientific authors and general prose editing. It integrates evidence mapping, contribution-centered argument, non-defensive academic expression, natural language editing and final claim preservation into one workflow. Academic use is the primary design focus; general writing remains supported without academic scaffolding.

## Use

Install the `evidence-first-writing` folder in an agent that supports SKILL.md, or import the packaged skill ZIP in a compatible interface. Platform-specific installation paths vary. The skill has no runtime scripts, network services or additional dependencies; source verification and file editing use whichever appropriate capabilities the host provides.

Example prompts:

- 使用 evidence-first-writing 润色这一段，不改变研究结论和数据。
- 使用 evidence-first-writing 重构全文叙事，建立主张与证据的对应关系，拒绝防御性写作和审计口吻。
- Use evidence-first-writing to revise the abstract for a concise, publication-ready argument. Preserve all supported findings and limitations.
- 使用 evidence-first-writing 压缩讨论部分，保留真实的适用边界。

## Design choices

The project draws inspiration from two MIT-licensed upstream skills. This implementation independently reorganizes their ideas, prioritizes research integrity, adds Chinese academic editing guidance and original synthetic acceptance cases, and defaults to one final draft. It does not guarantee publication outcomes or attempt to bypass AI-text detectors. It does not suppress material negative findings or erase scientific uncertainty. It is not affiliated with either upstream project.

See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) for upstream attribution and license terms. Structural validation does not constitute empirical benchmarking of writing quality.

## V1.1 integration review

The references now contain explicit crosswalks for all 26 Humanizer v4.0.0 diagnostics (H01-H26) and all 12 anti-defensive-writing principles (A01-A12), with documented editorial adaptations. The main workflow requires a second language pass, priority-aware diagnosis, and safe treatment of embedded text. The ordered decisions for unfavorable findings preserve scientific reporting integrity. The 16 synthetic cases are acceptance specifications; they are not measured benchmark outcomes. No independent model or manuscript benchmark has been run.
