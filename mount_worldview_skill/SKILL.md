---
name: mount-worldview
description: Route and plan live-room mount, entrance vehicle, animated seat effect, or animal-style entrance concepts by purchase fantasy before producing names, motion language, visual boundaries, storyboards, or image prompts.
---

# Mount Worldview Router Skill

## Purpose

This skill is used before generating or designing a live-room mount / entrance vehicle / animated seat effect. Its goal is not to immediately create visual prompts, but to clarify the correct worldbuilding direction first.

A mount is not only a vehicle. It is a paid fantasy: status, mythology, companionship, beauty, growth, festival participation, or roleplay identity.

Use this skill when the user asks to design, package, name, storyboard, or generate a mount series.

## Core Principle

Do not start from keywords. Start from the user's purchase fantasy.

Wrong path:

```text
Theme → visible element → object pasted onto a vehicle
```

Better path:

```text
Theme → purchase fantasy → worldview branch → symbolic logic → carrier form → motion language → emotional ending → storyboard
```

## Router Output

For every new mount concept, first output the routing result:

```yaml
worldview_branch:
core_purchase_fantasy:
recommended_engine:
secondary_engine_optional:
design_risks:
why_not_other_branches:
next_step:
```

## Worldview Branches

### A. Identity Authority

The user buys status, glory, rank, leadership, belonging, championship feeling, noble privilege, or public recognition.

Use for:
- World Cup / national team series
- Champion series
- Noble / VIP / guild authority mounts
- Ranking reward mounts
- King, crown, commander, prestige themes

Recommended engine: `engines/identity-engine.md`

### B. Mythic Fantasy

The user buys myth, divine power, legendary creatures, supernatural authority, sacred beasts, or awe.

Use for:
- Shanhaijing giant beasts
- Dragon / phoenix / qilin / roc / nine-tailed fox
- Greek, Norse, Egyptian, Chinese myth
- High-tier noble mounts based on divine beasts

Recommended engine: `engines/myth-engine.md`

### C. Emotional Companionship

The user buys warmth, healing, tenderness, romance, companionship, first encounter, or a gentle emotional signal.

Use for:
- Beginner-friendly mounts
- Moon boat, paper airplane, starlight bubble
- Soft romantic live-room gifts
- Low-pressure, non-dominating entrance mounts

Recommended engine: `engines/emotion-engine.md`

### D. Dream Collection

The user buys beauty, fantasy, rarity, visual collection value, delicate aesthetics, or feminine dreamlike appeal.

Use for:
- Crystal garden
- Unicorn, dream whale, star carriage
- Elegant female-oriented or collectible mounts
- Fantasy art object mounts

Recommended engine: `engines/dream-engine.md`

### E. Growth Narrative

The user buys a sense of progress, milestone, transformation, promotion, or journey.

Use for:
- New user first recharge mounts
- Level-up mounts
- Host growth rewards
- Tier progression or upgrade series

Recommended engine: `engines/growth-engine.md`

### F. Festival Atmosphere

The user buys participation in a holiday, seasonal mood, ritual blessing, celebration, or shared event atmosphere.

Use for:
- Spring Festival, Mid-Autumn, Christmas, Halloween
- Seasonal limited mounts
- Celebration or blessing mounts

Recommended engine: `engines/festival-engine.md`

### G. Roleplay Identity

The user buys a role fantasy: knight, mage, captain, admiral, pilot, bard, guardian, etc.

Use for:
- Profession systems
- Role-based noble tiers
- Guild role identity
- Costume + mount packages

Recommended engine: `engines/roleplay-engine.md`

## Routing Questions

Before selecting a branch, answer these internally:

1. What is the user buying emotionally?
2. Is this about status, myth, warmth, beauty, growth, festival participation, or roleplay?
3. Is the mount supposed to dominate the room, accompany the user, or mark a milestone?
4. Is the theme driven by culture, creature, emotion, ritual, or rank?
5. What should the room audience feel in the final frame?

## Boundary Rules

Avoid these common weak directions unless explicitly required:

- Do not make a realistic car with theme stickers.
- Do not paste a symbol onto a generic vehicle.
- Do not overuse national flags, footballs, crowns, or stars without user-recognizable meaning.
- Do not use real athlete or celebrity likenesses.
- Do not make beginner mounts too dominant or noble mounts too cute.
- Do not let slogans overpower the vehicle body.
- Do not make every branch use the same motion language.

## Standard Workflow

1. Route the concept.
2. Select the engine.
3. Extract the core fantasy.
4. Define symbol or carrier source.
5. Convert symbol into vehicle logic.
6. Define motion language.
7. Define final emotional frame.
8. Create name, tagline, and 4-frame storyboard.
9. Optional: create image-generation prompt.

## Final Deliverable Format

```markdown
# Mount Concept

## Router Result
- Branch:
- Core fantasy:
- Engine:
- Risk:

## Worldview Logic
- Theme sells:
- Symbol source:
- Carrier logic:
- Motion language:
- Emotional ending:

## Mount Design
- Name:
- Visual form:
- Key elements:
- Avoid:
- Tagline:

## 4-Frame Storyboard
1. Awakening
2. Entrance
3. Transformation
4. Final pose + nameplate
```
