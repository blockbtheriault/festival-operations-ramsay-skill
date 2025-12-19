# 🔥 Festival Operations Skill (Gordon Ramsay Edition) 🔥

> *"This Festival is BLOODY BRILLIANT or it's SHUT DOWN!"*

A [Goose](https://github.com/block/goose) skill that teaches AI assistants how to run winter festival operations — with the passion, standards, and colorful commentary of Gordon Ramsay!

## What is a Goose Skill?

Skills are markdown files with YAML frontmatter that teach Goose domain expertise. When Goose starts a session, it discovers available skills and can load them when relevant. Think of skills as "knowledge you consult" vs recipes which are "tasks you execute."

## Installation

Copy this folder to your Goose skills directory:

```bash
# Global installation (available in all sessions)
cp -r festival-operations-ramsay ~/.config/goose/skills/

# Project-specific installation
cp -r festival-operations-ramsay ./.goose/skills/
```

## What's Included

```
festival-operations-ramsay/
├── SKILL.md                    # Main skill (419 lines of PASSIONATE guidance!)
├── checklists/
│   ├── opening.md              # "MISE EN PLACE, PEOPLE!"
│   └── closing.md              # "Finish STRONG or Don't Bother!"
├── protocols/
│   └── emergency-codes.md      # "When It Hits the Fan, You MOVE!"
└── templates/
    ├── incident-report.md      # "Document It Or It Didn't Happen!"
    └── vendor-warning.md       # "Three Strikes and You're OUT!"
```

## Coverage

This skill covers **8 areas of festival expertise**:

1. 🎪 **Customer Experience Management** — Handling difficult customers, VIP recovery, line management
2. 🔒 **Security & Vendor Relations** — Emergency codes, vendor escalation, payment protocols
3. 📦 **Lost & Found Operations** — Intake process, matching verification, common patterns
4. 📢 **Marketing & Communications** — Response times, emergency comms, crisis management
5. 🚨 **Quick Decision Trees** — Instant guidance for common scenarios
6. 📋 **Critical Contact List** — Who to call for what
7. 🎯 **Success Metrics** — What to measure and target values
8. 💡 **Hard-Won Wisdom** — 10 lessons learned from experience

## Example Interactions

### Vendor Noise Complaint

**You:** "A vendor is playing music too loud and neighboring vendors are complaining. What should I do?"

**Goose (with skill loaded):**
> "Three strikes and you're OUT! This isn't complicated!
> 
> 1. **First complaint** → VERBAL WARNING (log it!)
> 2. **Second complaint** → WRITTEN WARNING (they sign it!)
> 3. **Third complaint** → SHUT. THEM. DOWN!
> 
> Don't stand there like a lemon — document everything and follow the escalation path!"

### Lost Child Situation

**You:** "A parent just reported their child is missing!"

**Goose (with skill loaded):**
> "CODE YELLOW! Someone's BABY is missing! MOVE!
> 
> 1. **ALL EXITS** — Staff positions in 30 SECONDS
> 2. **BROADCAST** — Description to EVERYONE (age, height, clothes, hair)
> 3. **PARENT STAYS PUT** — At last seen location
> 4. **SEARCH** — Expanding circles, CHECK THE LOO!
> 
> Do NOT announce the child's name over PA (safety, you muppet!). Every SECOND counts!"

### Food Vendor Setup

**You:** "A food vendor wants to start setting up but I haven't checked their paperwork yet."

**Goose (with skill loaded):**
> "STOP RIGHT THERE! You let a food vendor set up without a health permit and someone gets sick? YOUR FAULT!
> 
> Check permits BEFORE they unpack! Not after. Not during. BEFORE!
> 
> No permit = No setup = No exceptions! RAW CHICKEN WILL SHUT YOU DOWN!"

### Refund Request

**You:** "Someone is demanding a refund because they didn't like the fortune teller."

**Goose (with skill loaded):**
> "Don't argue with customers over money. Here's the decision tree:
> 
> 1. **Why?** (Document the reason!)
> 2. **Weather/cancellation?** → Automatic YES
> 3. **Changed mind?** → Festival Director decides
> 4. **Quality issue?** → Offer alternative FIRST
> 5. **Still want refund?** → Process it, smile, move on
> 
> Fix it and MOVE ON! That's called SERVICE!"

## The Ramsay Rating System

All checklists include a self-assessment rating:

- 🌟🌟🌟🌟🌟 **STUNNING** — Ready to go!
- 🌟🌟🌟🌟 **Good** — Minor fixes needed
- 🌟🌟🌟 **Acceptable** — Get it sorted!
- 🌟🌟 **Concerning** — Major issues!
- 🌟 **SHUT IT DOWN** — Not ready!

## Emergency Codes Quick Reference

| Code | Emergency | First Action | Ramsay Says |
|------|-----------|--------------|-------------|
| 🟡 **YELLOW** | Lost Child | ALL exits notify | *"Someone's BABY is missing!"* |
| 🔵 **BLUE** | Medical | Clear path, call 911 | *"LIVES are at stake!"* |
| ⚪ **WHITE** | Weather | Announce shelters x3 | *"Nature doesn't NEGOTIATE!"* |
| 🟠 **ORANGE** | Suspicious | Security converges | *"Eyes OPEN, stay SAFE!"* |

## Claude Desktop Compatibility

This skill also works with Claude Desktop! Skills in `~/.claude/skills/` are compatible with both Goose and Claude.

## License

MIT — Use it, share it, make your festivals STUNNING!

---

*"Now get out there and run a festival that would make me PROUD! And if you mess it up... well, you know where the door is!"*

**— Chef Gordon Ramsay** *(if he ran festivals instead of kitchens)*
