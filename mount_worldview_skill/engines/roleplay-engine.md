# Roleplay Identity Engine

## Use When

Use this engine when the mount sells a role fantasy: knight, mage, captain, admiral, pilot, bard, guardian, hunter, alchemist, etc.

Typical projects:
- Profession systems
- Noble role levels
- Guild role identity
- Costume + mount packages
- Game-like identity progression

## Core Logic

```text
Role identity → authority / skill → symbolic equipment → role mount → entrance performance
```

## Key Questions

1. What role is the user playing?
2. What authority or skill defines this role?
3. What equipment symbolizes the role: sword, staff, ship, book, compass, flag, shield?
4. Does the mount extend the role's power?
5. What is the final entrance feeling: command, protection, magic, adventure, performance?

## Design Method

### 1. Define role fantasy

Examples:
- Knight: protection and honor
- Mage: magic and mystery
- Admiral: command and fleet authority
- Bard: music and charm
- Pilot: speed and exploration

### 2. Extract symbolic equipment

Examples:
- Knight: shield, lance, holy steed
- Mage: staff, spell circle, floating book
- Admiral: flagship, compass, ocean map

### 3. Convert equipment into mount

Examples:
- Spell circle becomes a floating arcane platform.
- Flagship miniature becomes a ceremonial command ship.
- Shield expands into a guardian lion mount.

## Output Template

```yaml
role_identity:
role_authority:
symbolic_equipment:
carrier_form:
motion_language:
final_emotion:
mount_name:
tagline:
visual_boundaries:
storyboard:
  - frame_1:
  - frame_2:
  - frame_3:
  - frame_4:
```
