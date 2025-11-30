# BMAD v6 Home Practice - Quick Start Card

## 🎯 Everything You Need on One Page

---

## Step 1: Install (5 minutes)

```bash
# Must have: Node.js from nodejs.org

mkdir my-bmad-practice
cd my-bmad-practice
npx bmad-method@alpha install
```

**What you get**: bmad/ folder with 19 agents and workflows

---

## Step 2: Your First Project (3-4 hours)

### Build: Simple Task Manager

**Phase 1: Analysis** (15 mins)
```
/analyst
"I want to build a task manager. Help me analyze what features I need."
→ Creates: bmad/analysis.md
```

**Phase 2: Planning** (40 mins)
```
/pm
"Create PRD based on bmad/analysis.md"
→ Creates: bmad/prd.md

/architect
"Design system based on bmad/prd.md - Python CLI, JSON storage"
→ Creates: bmad/architecture.md
```

**Phase 3: Solutioning** (15 mins)
```
/architect
"Create detailed tech spec for implementation"
→ Updates: bmad/tech-spec.md
```

**Phase 4: Implementation** (90 mins)
```
/sm
"Generate stories from bmad/prd.md and bmad/architecture.md"
→ Creates: bmad/stories/story-1.md, story-2.md, etc.

/dev
"Implement story 1 from bmad/stories/story-1.md"
→ Creates: src/models.py

[Repeat for each story]

/tea
"Create tests based on all stories"
→ Creates: tests/test_*.py

/tech-writer
"Document everything from bmad/ artifacts"
→ Creates: README.md
```

**You get**: Working task manager + complete BMAD artifacts

---

## Step 3: Practice More (Weeks 2-4)

### 5 Applications to Try

1. **Task Manager** ⭐ - Your first (above)
2. **Recipe Organizer** ⭐ - Python + JSON
3. **Note Taker** ⭐ - Zero dependencies
4. **Snippet Manager** ⭐⭐ - Single HTML file
5. **Journal with AI** ⭐⭐ - Claude API integration

**Pick based on interest!**

---

## Quick Reference

### BMAD Agents

```
/analyst      - Explore and analyze
/pm           - Product requirements
/architect    - System design
/sm           - Create user stories
/dev          - Write code
/tea          - Create tests
/ux-designer  - User experience
/tech-writer  - Documentation
/bmad-master  - Help/orchestration
```

### Typical Flow

```
/analyst → /pm → /architect → /sm → /dev → /tea → /tech-writer
```

### Common Commands

```bash
# Install BMAD
npx bmad-method@alpha install

# Check version
npm list bmad-method

# View workflows
cat bmad/bmm/workflows/README.md

# Run your app
python src/task_manager.py

# Run tests
pytest tests/
```

---

## Troubleshooting

**Agent not activating?**
→ Try `*analyst` or check your IDE's command format

**No bmad/ folder?**
→ Re-run `npx bmad-method@alpha install` in project directory

**Agent doesn't reference artifacts?**
→ Say: "Based on bmad/prd.md, create..."

**Taking too long?**
→ First project takes 1.5-2x estimated time (normal!)

**Stuck?**
→ Read: bmad-v6-home-practice-guide.md troubleshooting section

---

## Success Checklist

After first project, you should have:

- [ ] bmad/ folder with analysis, prd, architecture
- [ ] bmad/stories/ with 5-6 story files
- [ ] src/ with working code
- [ ] tests/ with passing tests
- [ ] README.md documentation
- [ ] Understanding of 4-phase workflow
- [ ] Confidence with agent collaboration

---

## Your Learning Path

**Week 1**: Task Manager (complete workflow)  
**Week 2**: Your choice (explore variations)  
**Week 3**: Different complexity (challenge yourself)  
**Week 4**: Your own idea (apply independently)

**Result**: BMAD mastery + useful tools

---

## Resources

**Guides**:
- bmad-v6-home-practice-guide.md (full details)
- bmad-v6-first-app-walkthrough.md (step-by-step)

**Official**:
- GitHub: github.com/bmad-code-org/BMAD-METHOD
- After install: bmad/bmm/README.md
- Community: Discord (link in GitHub)

**Help**:
- Troubleshooting in guides
- BMAD Discord community
- Your instructor/team

---

**Ready? Install BMAD and build your first app this week!** 🚀

```bash
npx bmad-method@alpha install
```

**Then follow: bmad-v6-first-app-walkthrough.md**
