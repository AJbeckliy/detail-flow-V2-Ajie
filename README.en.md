# DetailFlow

[简体中文](README.md) · English · [Releases](https://github.com/AJbeckliy/detail-flow-V2-Ajie/releases) · [Security](SECURITY.md) · [MIT license](LICENSE)

Turn product photos into a multi-section e-commerce page with Codex or another local agent. Review the copy and layout in an editable HTML page before you approve image generation. You can revise individual sections and keep the original images and prompts.

## Examples

- [Pet harness and leash, 16 sections](assets/examples/pet-harness-16-panels.png) · See how the page moves from the main product shot to use cases and close-ups.
- [Men's underwear](assets/examples/mens-underwear-full.png) · Compare the fabric details, construction and size guide.

## Install

Use an agent that can read local files, run Python scripts and inspect images. Both backends use Python 3.10 or later and Pillow. Choose the backend before setup.

| Backend | What you need |
| --- | --- |
| Starcanvas (SynMew Infinite Canvas) | [Desktop app for Windows or macOS](https://pan.quark.cn/s/cf3c1e40528d) and a trusted local MCP connection. Repairs create new nodes on the same canvas. |
| Direct image API | Your provider's HTTPS endpoint, exact model ID and a locally stored API key. The provider must match a [supported protocol](references/api-execution.md). This route works without Starcanvas. |

Give your agent this instruction.

```text
Install DetailFlow from https://github.com/AJbeckliy/detail-flow-V2-Ajie.
Ask me to choose Starcanvas or a direct image API before checking dependencies.
If I choose the API, skip Starcanvas setup. Do not generate images during installation.
```

You can also download the source ZIP from [Releases](https://github.com/AJbeckliy/detail-flow-V2-Ajie/releases), extract the entire folder and give it to your agent. For upgrades, back up the previous installation and follow the [installation guide](references/installation.md) to verify the installed version.

For API mode, use your host's secret store or the local `DETAIL_FLOW_API_KEY` environment variable. Keep keys out of prompts and project files. Check [provider compatibility](references/backend-selection.md) before uploading assets. A successful check does not authorize paid requests.

## Try a page

Attach a product photo and a style reference. Include any verified specifications and approved wording.

```text
Use DetailFlow to plan an eight-section product page in English.
Image 1 shows my product. Use image 2 for visual style only.
Keep the packaging text exactly as shown. Flag missing specifications.
Give me an editable copy and layout review. Wait for my approval before generating images.
```

1. **Plan.** The agent separates product facts from style cues and gives each section a distinct buyer question.
2. **Review.** Edit copy, move text boxes and add notes in the [HTML editor](references/copy-review-editor.md). Export your changes and confirm the plan.
3. **Generate.** Approve the backend, input files, batch size and any costs. The default is eight sections. You can request a different count, aspect ratio or a small preview first.
4. **Inspect and revise.** Check spelling, shape, color, claims and consistency across the set. Request changes to specific sections and keep the earlier versions.
5. **Deliver.** Collect the selected originals in order, together with the selection record and image counts. If an API download fails after generation succeeds, recover the existing job before considering another paid request.

### Starcanvas defaults

The default model is `PT2.5-稳定` at 1K with a 9:16 aspect ratio. You can request other supported ratios such as 16:9 or 4:5. In API mode the chosen provider and model determine supported sizes and inputs.

## Project files

- [SKILL.md](SKILL.md) defines how the agent handles planning, approval and delivery.
- [Reviewed workflow](references/reviewed-workflow.md) covers product facts, reference roles and final checks.
- [Execution guide](references/unified-executor.md) covers generation, recovery and revision history.
- [Scripts](scripts/) include the installer, execution tools and regression tests. [Examples](examples/) contain sample task and layout files.

To check the contents of a downloaded release, run `python scripts/skill_release.py verify` from the extracted folder. This compares the files against the included manifest. Obtain the package from a trusted source.

## License

The original code, skill instructions and documentation are available under the [MIT License](LICENSE). Commercial use, modification and redistribution in proprietary products are allowed. Keep the copyright and permission notices with copies or substantial portions of the software.

The showcase images in `assets/examples/` are excluded from the MIT grant. Check permission separately before reusing them. Third-party marks, materials, software and services remain subject to their respective rights and terms.
