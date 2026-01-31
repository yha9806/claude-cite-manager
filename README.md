# Claude Cite Manager

A Claude Code skill for verifying and managing academic paper citations.

## Features

- **CrossRef Validation**: Detect discrepancies between local BibTeX and CrossRef metadata
- **Official Source Fetching**: Fetch authoritative BibTeX from ACL Anthology, IEEE Xplore, Springer, NeurIPS, etc.
- **OpenAlex Integration**: Verify papers without DOI using title-based search
- **Playwright Support**: Handle JavaScript-rendered pages (CVF, NeurIPS)
- **Completeness Checks**: Detect missing recommended fields (pages, doi, address)

## Installation

Add to your project's `.claude/commands/` directory:

```bash
mkdir -p .claude/commands
cp commands/cite-manager.md .claude/commands/
```

## Usage

```
/cite-manager                           # Verify current paper directory
/cite-manager paper1                    # Verify specific paper
/cite-manager --fetch kim2024prometheus # Fetch official BibTeX for entry
/cite-manager --batch                   # Batch fetch official BibTeX
```

## Core Principles

### CrossRef Limitations

**CrossRef can only detect differences, NOT verify correctness!**

```
CrossRef reports difference → Useful signal, needs verification
CrossRef reports match      → ⚠️ NOT proof of correctness!
```

### Verification Priority

| Priority | Source | Role | Method |
|----------|--------|------|--------|
| **1** | Official Publisher | **Only Authority** | WebFetch / Playwright |
| **2** | CrossRef | Difference Signal | API auto-detect |
| ~~3~~ | ~~CrossRef match~~ | ~~Not trustworthy~~ | - |

### Official Sources

| Venue | Official Publisher | Fallback | Method |
|-------|-------------------|----------|--------|
| CVPR/ICCV/WACV | **IEEE Xplore** | DBLP | WebFetch |
| ECCV | Springer | DBLP | WebFetch |
| ACL/EMNLP/NAACL | **ACL Anthology** | DBLP | WebFetch `.bib` |
| NeurIPS | NeurIPS Proceedings | DBLP | **Playwright** |
| ICML | PMLR | DBLP | WebFetch |

## Known Issues

### IEEE Page Number Conflicts

CVF OpenAccess page numbers may differ from IEEE Xplore official pages:

| Entry | IEEE Xplore | CVF OpenAccess | Correct |
|-------|-------------|----------------|---------|
| `goyal2017vqa` | **6325-6334** | 6904-6913 | IEEE |

**Always trust IEEE Xplore for IEEE conference papers.**

## Version History

- **v3.4** (2026-01-31): New paper verification via ACL Anthology direct fetch
- **v3.3**: OpenAlex integration for papers without DOI
- **v3.2**: Completeness checks for recommended fields
- **v3.1**: Multi-source cross-validation for IEEE conferences
- **v3.0**: Official source priority over CrossRef

## License

MIT
