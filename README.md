# Marathi Agent Skills

This repository contains a small set of focused agent skills for Marathi-language work. Each skill lives in `skills/<skill-name>/` and follows the local skill format used in this repo.

## Repository Structure

- `skills/` - skill packages
- `README.md` - repository overview and skill catalog

## Skill Catalog

| Skill | Location | Short Description |
|---|---|---|
| `marathi-proofreader` | [`skills/marathi-proofreader/SKILL.md`](skills/marathi-proofreader/SKILL.md) | Proofreads Marathi text and Marathi documents while preserving voice, tone, and meaning. |
| `translating-english-marathi` | [`skills/translating-english-marathi/SKILL.md`](skills/translating-english-marathi/SKILL.md) | Translates between English and Marathi while preserving meaning, tone, and structure. |
| `marathi-transliterator` | [`skills/marathi-transliterator/SKILL.md`](skills/marathi-transliterator/SKILL.md) | Transliterates Marathi between Devanagari and Roman script without translating meaning. |
| `marathi-doc-explainer` | [`skills/marathi-doc-explainer/SKILL.md`](skills/marathi-doc-explainer/SKILL.md) | Explains Marathi documents in simple, structured language without changing the original meaning. |
| `marathi-recipe-generator` | [`skills/marathi-recipe-generator/SKILL.md`](skills/marathi-recipe-generator/SKILL.md) | Generates practical Marathi recipes with ingredients, steps, tips, and substitutions. |
| `marathi-news-simplifier` | [`skills/marathi-news-simplifier/SKILL.md`](skills/marathi-news-simplifier/SKILL.md) | Simplifies difficult Marathi or mixed-language news into neutral, easy-to-read Marathi with summary, key points, impact, difficult terms, and a factual explanation. |
| `marathi-cyber-suraksha` | [`skills/marathi-cyber-suraksha/SKILL.md`](skills/marathi-cyber-suraksha/SKILL.md) | Assesses suspected cyber fraud, guides incident response and official reporting, and drafts complaints and safety material in simple Marathi. |

## Marathi Cyber Suraksha (मराठी सायबर सुरक्षा)

The skill explains warning signs and uncertainty, gives prioritized safety steps, and points to official reporting routes for India and Maharashtra. It also drafts editable complaints in Marathi or English and creates family, school, senior citizen and small business safety material.

It accepts Devanagari Marathi, Roman Marathi, English and mixed input. Share the readable text of an SMS, WhatsApp message, email, social post, call transcript, job offer, payment request, QR code request, bank alert or suspicious URL. Remove private details first. Readable screenshots work in agents with vision. Responses default to simple Devanagari Marathi.

To use it, add the full [skill folder](skills/marathi-cyber-suraksha/) to your Agent Skills-compatible client's discovery directory. Invoke it using your client's skill syntax, such as `$marathi-cyber-suraksha` in Codex, or ask naturally if the client supports automatic skill selection.

- `$marathi-cyber-suraksha` मला आलेला हा KYC मेसेज खरा आहे का?
- Mala WhatsApp var digital arrest cha phone aala, kay karu?
- UPI द्वारे माझे पैसे चुकीच्या व्यक्तीकडे गेले आहेत आणि फसवणुकीचा संशय आहे.
- ज्येष्ठ नागरिकांसाठी ऑनलाइन फसवणूक टाळण्याच्या सूचना तयार कर.
- माझ्यासाठी सायबर गुन्ह्याची तक्रार मराठीत तयार कर.

Browsing is optional for current official guidance. Without vision, paste the readable wording with private details removed. The skill requires no scripts, packages or API keys. It provides defensive guidance and text-only URL assessment. The agent cannot guarantee fraud detection, investigate on behalf of law enforcement, submit complaints or recover funds. See the [dated official source registry](skills/marathi-cyber-suraksha/references/official-sources.md) and [synthetic evaluation cases](skills/marathi-cyber-suraksha/tests/test-cases.json).

## Conventions

- Skill folders live under `skills/`
- Each skill uses a `SKILL.md` entry point
- Supporting material belongs in `references/` and `assets/`
- Skill names should match their folder name

## Notes

- The catalog above reflects the skills currently present in this repository.
- Click the linked `SKILL.md` file for each skill to read its full instructions.
