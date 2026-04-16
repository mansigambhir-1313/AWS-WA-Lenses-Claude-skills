# AWS Well-Architected Lenses — Claude Code Skills Collection

A collection of **15 Claude Code skills**, one per official AWS Well-Architected Lens. Each skill captures the complete AWS Lens whitepaper (extracted from AWS's official PDFs) so Claude can invoke the right Lens automatically when you ask a domain-specific architecture question.

This complements the main [Well-Architected-Claude-skill](https://github.com/mansigambhir-1313/Well-Architected-Claude-skill-) (Framework + 6 pillars) and the separate [AWS-GenAI-Lens-Claude-skill](https://github.com/mansigambhir-1313/AWS-GenAI-Lens-Claude-skill) (Generative AI Lens).

---

## What's included

| Folder | Lens | Pages | Size |
|---|---|---:|---:|
| `aws-lens-analytics/` | **Data Analytics Lens** — lakehouse, ETL, streaming, Athena/Redshift/QuickSight | 142 | 286 KB |
| `aws-lens-connected-mobility/` | **Connected Mobility Lens** — telemetry, OTA, FleetWise | 145 | 304 KB |
| `aws-lens-container-build/` | **Container Build Lens** — image design, supply chain, SBOM | 63 | 107 KB |
| `aws-lens-devops/` | **DevOps Guidance** — culture, delivery, SRE, platform engineering | 236 | 530 KB |
| `aws-lens-financial-services-industry/` | **Financial Services Industry Lens** — regulated FSI workloads | 193 | 417 KB |
| `aws-lens-games-industry/` | **Games Industry Lens** — game backends, GameLift, live services | 179 | 374 KB |
| `aws-lens-government/` | **Government Lens** — public-sector, compliance, data sovereignty | 72 | 127 KB |
| `aws-lens-healthcare-industry/` | **Healthcare Industry Lens** — HIPAA, PHI, HL7/FHIR | 81 | 146 KB |
| `aws-lens-hybrid-networking/` | **Hybrid Networking Lens** — Direct Connect, Transit Gateway, VPN | 101 | 168 KB |
| `aws-lens-iot/` | **IoT Lens** — device mgmt, IoT Core, Greengrass, telemetry | 244 | 537 KB |
| `aws-lens-machine-learning/` | **Machine Learning Lens** — SageMaker, feature stores, MLOps | 370 | 797 KB |
| `aws-lens-migration/` | **Migration Lens** — 7 Rs, factory model, landing zones | 138 | 256 KB |
| `aws-lens-saas/` | **SaaS Lens** — tenant isolation, metering, cell-based arch | 88 | 163 KB |
| `aws-lens-sap/` | **SAP Lens** — HANA, S/4HANA, sizing, DR | 187 | 363 KB |
| `aws-lens-serverless-applications/` | **Serverless Applications Lens** — Lambda, API Gateway, EventBridge | 104 | 161 KB |

**Totals: 2,343 pages, ~4.8 MB of structured Lens content**, all sourced directly from the official AWS PDFs on `docs.aws.amazon.com`.

---

## Install — pick a Lens (recommended)

You probably don't need every Lens. Install only the ones relevant to your work.

```bash
cd ~/.claude/skills

# clone the whole collection as a staging area (don't use this as the skill dir itself)
git clone https://github.com/mansigambhir-1313/AWS-WA-Lenses-Claude-skills.git /tmp/aws-wa-lenses

# install just the ones you need
cp -r /tmp/aws-wa-lenses/aws-lens-saas ~/.claude/skills/
cp -r /tmp/aws-wa-lenses/aws-lens-machine-learning ~/.claude/skills/
cp -r /tmp/aws-wa-lenses/aws-lens-serverless-applications ~/.claude/skills/
# ...etc

# restart Claude Code
```

## Install — all 15 Lenses at once

```bash
git clone https://github.com/mansigambhir-1313/AWS-WA-Lenses-Claude-skills.git /tmp/aws-wa-lenses
for d in /tmp/aws-wa-lenses/aws-lens-*; do
  cp -r "$d" ~/.claude/skills/
done
# restart Claude Code
```

After restart, Claude will auto-invoke the right Lens based on your prompt topic.

---

## Usage examples

Claude picks the right Lens from the prompt topic. Examples of what triggers each:

- **Serverless:** *"Review this Lambda + API Gateway + DynamoDB architecture."*
- **SaaS:** *"How should I isolate tenants in our control plane vs. data plane?"*
- **Machine Learning:** *"What's the MLOps reference architecture from the ML Lens for our SageMaker pipeline?"*
- **IoT:** *"We're deploying 10M devices — guide me through IoT Core and Greengrass per the IoT Lens."*
- **Financial Services:** *"Map our core-banking design to FSI Lens best practices (data residency, audit, separation of duties)."*
- **Healthcare:** *"Is our PHI handling aligned with the Healthcare Industry Lens? HIPAA audit checklist, please."*
- **Analytics:** *"Review our lakehouse against the Data Analytics Lens — identify gaps."*
- **Games:** *"Matchmaking + session + leaderboard design per the Games Industry Lens."*
- **SAP:** *"Sizing an S/4HANA on AWS per the SAP Lens — memory, storage, backup, DR."*
- **Container Build:** *"Harden our container image pipeline per the Container Build Lens (scanning, provenance, SBOM)."*
- **DevOps:** *"Apply DevOps Guidance — value stream, SRE golden signals, platform-engineering model."*
- **Government:** *"Classified workload design per the Government Lens."*
- **Hybrid Networking:** *"Direct Connect + Transit Gateway + VPN design per the Hybrid Networking Lens."*
- **Connected Mobility:** *"Vehicle telemetry + OTA updates design per the Connected Mobility Lens."*
- **Migration:** *"Apply the 7 Rs and factory model from the Migration Lens to our 400-app migration."*

---

## Keeping it fresh

AWS refreshes Lens whitepapers periodically. To update a Lens:

```bash
# maintainer only — downloads the latest PDF and refreshes the extracted markdown
curl -sSL "https://docs.aws.amazon.com/pdfs/wellarchitected/latest/saas-lens/wellarchitected-saas-lens.pdf" \
  -o /tmp/saas.pdf

# extract text-only (no images) via pymupdf — fast
python -c "
import fitz, pathlib
doc = fitz.open('/tmp/saas.pdf')
text = '\n\n'.join(p.get_text('text') for p in doc)
pathlib.Path('aws-lens-saas/references/saas-lens.md').write_text(text)
"

git commit -am "refresh saas-lens $(date +%Y-%m)" && git push
```

Teammates pull:
```bash
cd ~/.claude/skills/aws-lens-saas && git pull
```

---

## How this collection was built

Each Lens follows the same reproducible pipeline:

1. **Download** — `curl` fetches the official AWS PDF from `docs.aws.amazon.com/pdfs/wellarchitected/latest/<lens>/`
2. **Extract text** — `pymupdf` (fitz) extracts clean markdown, skipping embedded images (keeps skill size lean; AWS Lens PDFs have huge repeated diagram assets)
3. **Stage skill** — minimal `SKILL.md` + `references/<lens>.md` with full text
4. **Package + install** — [Skill Seekers](https://skillseekersweb.com/) `package --target claude` + `install-agent --agent claude`

For deeper SKILL.md polish per Lens, run `skill-seekers enhance ~/.claude/skills/aws-lens-<name>` (optional, uses your Claude Code subscription in LOCAL mode — no API key needed).

---

## Related repos

- [Well-Architected-Claude-skill](https://github.com/mansigambhir-1313/Well-Architected-Claude-skill-) — Framework + 6 pillars + WA Tool userguide
- [AWS-GenAI-Lens-Claude-skill](https://github.com/mansigambhir-1313/AWS-GenAI-Lens-Claude-skill) — Generative AI Lens (built from the 261-page PDF)

Install all three for complete AWS Well-Architected coverage inside Claude Code.

---

## License & credits

- Source content © Amazon Web Services, licensed under AWS's documentation terms. This collection indexes and references AWS's public Lens whitepapers; it does not republish them verbatim beyond fair use for on-device reference.
- Build tooling: [Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers), [PyMuPDF](https://pymupdf.readthedocs.io/)
- Maintainer: [@mansigambhir-1313](https://github.com/mansigambhir-1313)
