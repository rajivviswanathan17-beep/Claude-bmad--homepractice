# Your First BMAD v6 Application: Step-by-Step Walkthrough

## Complete Example: Simple Task Manager

This is a **complete walkthrough** of building your first application with BMAD v6 Alpha. Follow along exactly, then use this pattern for your own projects.

---

## Setup (5 minutes)

### Step 1: Create Project
```bash
mkdir task-manager-bmad
cd task-manager-bmad
```

### Step 2: Install BMAD v6 Alpha
```bash
npx bmad-method@alpha install
```

**Follow prompts**:
- Select: BMad Method (BMM)
- Skip: Game development (unless interested)
- Install location: Current directory

**You'll see**:
```
✅ BMAD installed successfully!
📁 Files created in: ./bmad/
```

### Step 3: Verify
```bash
ls bmad/
# Should see: core/ bmm/ cis/ _cfg/
```

**You're ready!**

---

## ⏱️ About Time Estimates in This Walkthrough

### Set Realistic Expectations

**Time estimates shown**:
- Analysis: 15 minutes
- Planning: 40 minutes  
- Solutioning: 15 minutes
- Implementation: 90 minutes
- **Total listed**: ~2.5 hours

**Your actual FIRST time**:
- Expect: **3.5-4 hours total**
- Why: Learning the workflow + exploring agents + iterations
- This is completely normal!

**As You Gain Experience**:
- **Project 2-3**: Time estimates become more accurate
- **Project 4-5**: You'll match or beat estimates
- **Project 6+**: BMAD becomes second nature, even faster

**First Project Goal**: 
- ✅ Understand the workflow (not speed)
- ✅ Experience all four phases
- ✅ See how agents connect
- ✅ Build confidence

**Don't worry if it takes longer - you're investing in learning, not racing!**

---

## Phase 1: ANALYSIS (15 minutes)

### Step 1: Open Your IDE
- Open VS Code or your preferred IDE
- Open the task-manager-bmad folder
- Start your AI assistant (Claude Code, Continue, Cursor, etc.)

### Step 2: Activate Analyst Agent

**Understanding Agent Activation First**:

**How BMAD Agents Work**:
- Agents are activated using slash commands in your AI assistant
- Format: `/agent-name` (e.g., `/analyst`, `/pm`, `/dev`)
- The agent activates with its specialized role and personality
- You then give it tasks following its workflow expertise

**Where to Type These Commands**:
- **Claude Code**: Type `/analyst` directly in the chat
- **Cursor AI**: Type `/analyst` in the AI chat panel
- **VS Code with Continue**: Type `/analyst` in Continue chat
- **claude.ai web**: Act as the agent role yourself using workflow files

**What to Expect**:
- Agent introduces itself: "I'm the Analyst agent..."
- Agent asks how it can help with its specialty
- Agent follows structured workflows for its domain
- Outputs are saved to bmad/ folder (in IDE integrations)

**Now let's activate Analyst**:

**Type in your AI assistant**:
```
/analyst
```

**Or** (depending on your IDE):
```
*analyst
```

**Analyst will introduce itself!**

### Step 3: Start Analysis

**Say to Analyst**:
```
I want to build a personal task manager. Help me analyze what features would make it actually useful.

Use your brainstorming workflow to explore:
- What frustrates me about current to-do apps?
- What features do I actually need vs nice-to-have?
- What's the simplest approach that solves my problem?

Let's think through this together.
```

### What Happens

**Analyst will**:
1. Ask clarifying questions about your needs
2. Suggest features you haven't thought of
3. Help prioritize must-haves
4. Document findings in `bmad/analysis.md`

**You participate** by answering questions and steering the conversation.

**Time**: 10-15 minutes of dialogue

### Your Output

**File created**: `bmad/analysis.md`

**Contains**:
- Problem statement
- User needs identified
- Feature exploration
- Recommended focus areas
- Prioritization suggestions

**Example excerpt**:
```markdown
# Task Manager Analysis

## Problem Statement
Current to-do apps are too complex. Need something simple for daily tasks.

## Must-Have Features
1. Add tasks quickly (title, priority, due date)
2. See today's tasks
3. Mark complete
4. Simple priority system

## Nice-to-Have
1. Tags/categories
2. Recurring tasks
3. Mobile sync

## Recommended MVP
Focus on must-haves only. JSON file storage. Python CLI.
```

---

## Phase 2: PLANNING (40 minutes)

### Step 1: Activate PM Agent

```
/pm
```

### Step 2: Request PRD

**Say to PM**:
```
Based on the analysis in bmad/analysis.md, create a Product Requirements Document.

Focus on:
- MVP feature set only
- Simple JSON storage (no database)
- Python CLI application
- Clear user stories with acceptance criteria

Use your PRD creation workflow.
```

### What Happens

**PM Agent will**:
1. Review the analysis document
2. Ask clarifying questions
3. Create comprehensive PRD
4. Generate user stories
5. Define acceptance criteria
6. Save to `bmad/prd.md`

**Interaction style**:
```
PM: "I see from analysis we want priority system. Should this be 1-5 scale or High/Medium/Low?"
You: "Let's do High/Medium/Low - simpler"
PM: "Got it. For due dates, required or optional?"
You: "Optional - not all tasks have deadlines"
[Continue dialogue]
```

### Your Output

**File created**: `bmad/prd.md`

**Contains**:
- Product overview
- Target users (you!)
- Feature specifications
- User stories (6-8 stories)
- Acceptance criteria per story
- Out of scope items
- Success metrics

**Example PRD section**:
```markdown
## User Stories

### Story 1: Add Task
**As a** user  
**I want to** quickly add tasks with priority and optional due date  
**So that** I can capture todos without friction

**Acceptance Criteria**:
- Given I run `task add "Buy groceries" --priority high --due tomorrow`
- When the command executes
- Then the task is stored in tasks.json
- And I see confirmation message
- And task appears in `task list`
```

### Step 3: Activate Architect Agent

```
/architect
```

**Say to Architect**:
```
Based on the PRD at bmad/prd.md, create technical architecture.

Guidelines:
- Python 3.11+
- JSON file storage (tasks.json)
- CLI using argparse
- Modular design
- Keep it simple for MVP

Follow your architecture workflow.
```

### What Happens

**Architect Agent will**:
1. Review PRD requirements
2. Design system architecture
3. Define data models
4. Specify file structure
5. Detail key algorithms
6. Save to `bmad/architecture.md`

### Your Output

**File created**: `bmad/architecture.md`

**Contains**:
- System overview diagram
- Technology stack
- Data models (JSON schema)
- File/module structure
- Key algorithms (priority sorting)
- Non-functional requirements
- Technical decisions and rationale

**Example architecture section**:
```markdown
## Data Model

```json
{
  "tasks": [
    {
      "id": 1,
      "title": "Buy groceries",
      "priority": "high",
      "due_date": "2024-12-01",
      "status": "pending",
      "created_at": "2024-11-29T10:00:00",
      "tags": ["personal", "errands"]
    }
  ]
}
```

## File Structure
```
src/
├── task_manager.py  # Main CLI
├── models.py        # Task class
├── storage.py       # JSON operations
└── utils.py         # Priority sorting
```
```

---

## Phase 3: SOLUTIONING (15 minutes)

### Step 1: Architect Finalizes Design

**Still with Architect**:
```
/architect

"Create detailed technical specification with:
- Complete class design for Task
- Detailed storage.py specification
- Priority calculation algorithm
- CLI command structure

Make this implementation-ready."
```

### Your Output

**File created/updated**: `bmad/tech-spec.md`

**Contains**:
- Detailed class definitions
- Method signatures
- Algorithm pseudocode
- Implementation notes

---

## Phase 4: IMPLEMENTATION (90 minutes)

### Step 1: Scrum Master Creates Stories

```
/sm
```

**Say to SM**:
```
Generate implementation stories from:
- bmad/prd.md
- bmad/architecture.md

Create story files for each feature, with:
- Story description
- Acceptance criteria
- Implementation guidance
- Test requirements

Use your story generation workflow.
```

### What Happens

**SM Agent creates**:
```
bmad/stories/
├── story-1-task-model.md
├── story-2-json-storage.md
├── story-3-add-task-cli.md
├── story-4-list-tasks.md
├── story-5-complete-task.md
└── story-6-priority-sorting.md
```

**Each story file is detailed** with everything Dev agent needs!

### Step 2: Developer Implements Stories

```
/dev
```

**Say to Dev**:
```
Implement Story 1 from bmad/stories/story-1-task-model.md

Create the Task model class with:
- All fields from the story
- Validation logic
- Methods specified

Follow coding standards in architecture document.
```

### What Happens

**Dev Agent**:
1. Reads the story file (has full context!)
2. References architecture document
3. Implements according to specifications
4. Creates `src/models.py`
5. Adds proper error handling
6. Includes type hints and docstrings

**You review and test**:
```python
# Dev creates:
class Task:
    def __init__(self, title: str, priority: str = "medium", ...):
        self.validate_priority(priority)
        # ... implementation

# You test:
python3
>>> from src.models import Task
>>> t = Task("Test task", priority="high")
>>> print(t)
```

**Iterate if needed**:
```
/dev
"The Task class looks good, but can you add a method to check if task is overdue?"
```

### Step 3: Continue for Each Story

```
/dev
"Now implement Story 2 from bmad/stories/story-2-json-storage.md"

[Dev creates src/storage.py]

/dev
"Implement Story 3 from bmad/stories/story-3-add-task-cli.md"

[Dev creates src/task_manager.py with CLI]

[Continue for all stories]
```

**By the end**: Complete working application!

### Step 4: Test Engineer Validates

```
/tea
```

**Say to TEA**:
```
Create comprehensive test suite based on:
- Stories in bmad/stories/
- Code in src/

Generate:
- tests/test_models.py (unit tests for Task class)
- tests/test_storage.py (JSON operations)
- tests/test_cli.py (CLI functionality)
- tests/test_integration.py (end-to-end)

Aim for 85%+ coverage.
```

### What Happens

**TEA Agent**:
1. Reviews all story acceptance criteria
2. Generates thorough test cases
3. Creates test fixtures
4. Implements pytest tests
5. Ensures edge cases covered

**You run tests**:
```bash
pytest tests/ -v
# Should see all tests passing!
```

### Step 5: Tech Writer Documents

```
/tech-writer
```

**Say to Tech Writer**:
```
Create user documentation based on:
- bmad/prd.md
- src/task_manager.py

Generate:
- README.md with installation and usage
- User guide with examples
- Command reference
- Troubleshooting section
```

### Your Final Output

```
task-manager-bmad/
├── bmad/                       # BMAD artifacts
│   ├── analysis.md             # From Analyst
│   ├── prd.md                  # From PM
│   ├── architecture.md         # From Architect
│   ├── tech-spec.md            # From Architect
│   └── stories/                # From Scrum Master
│       ├── story-1-task-model.md
│       ├── story-2-json-storage.md
│       ├── story-3-add-task-cli.md
│       ├── story-4-list-tasks.md
│       ├── story-5-complete-task.md
│       └── story-6-priority-sorting.md
├── src/                        # From Developer
│   ├── task_manager.py
│   ├── models.py
│   ├── storage.py
│   └── utils.py
├── tests/                      # From Test Engineer
│   ├── test_models.py
│   ├── test_storage.py
│   └── test_cli.py
├── data/
│   └── tasks.json              # Runtime data
└── README.md                   # From Tech Writer
```

**You have**:
- ✅ Working task manager
- ✅ Complete BMAD artifact trail
- ✅ Professional documentation
- ✅ Comprehensive tests
- ✅ Production-ready code

**All from BMAD agents working together!**

---

## 💡 What You Just Learned

### The BMAD Pattern

**1. Structured Progression**:
- Analysis → Planning → Solutioning → Implementation
- Each phase builds on the last
- No skipping ahead
- Clear handoffs between agents

**2. Agent Specialization**:
- Each agent has expertise
- PM doesn't write code
- Dev doesn't create PRDs
- Agents stay in their lane

**3. Artifact-Based Development**:
- Every agent creates documents
- Next agent references previous artifacts
- Full traceability
- Context preserved

**4. Human-in-the-Loop**:
- You guide each agent
- You validate outputs
- You make decisions
- Agents execute

**This is how BMAD works at scale!**

---

## 🔄 Now Practice Variations

### Variation 1: Skip Analysis

**For simpler projects**:
```bash
# Go straight to Planning
/pm
"Create PRD for [simple app]"

# Analysis phase optional for well-understood problems
```

### Variation 2: Abbreviated Planning

**For very simple features**:
```bash
/pm --scale simple
"Quick PRD for adding one feature"

# BMAD creates lighter artifacts automatically
```

### Variation 3: Extended Solutioning

**For complex design**:
```bash
/architect
[Creates architecture]

/ux-designer
[Creates detailed UX]

/architect
"Review UX designs and update architecture for UX requirements"

# Agents collaborate!
```

---

## 🎯 Your Next Steps

### Week 1: Master the Basic Pattern

**Day 1-2**: Build Task Manager (above)
- Follow every step exactly
- Don't skip agents
- Read all artifacts generated
- Time yourself: Track how long each phase takes

**Day 3**: Build Recipe Organizer
- Same pattern, different domain
- Try to remember workflow without looking
- Note what's becoming natural

**Day 4-5**: Build your choice:
- Note taker
- Book tracker
- Expense logger

**Goal**: BMAD workflow becomes muscle memory

### Week 2: Explore Variations

**Try**:
- Project with Analysis phase skipped
- Project with extended Solutioning
- Project using custom agent (create with BMB)
- Project at different scales (simple vs feature vs system)

**Goal**: Understand when to use which variation

### Week 3-4: Your Own Project

**Build something you actually want**:
- Use complete BMAD workflow
- Customize agents for your preferences
- Aim for production quality
- Document your learnings

**Goal**: Independently execute BMAD from start to finish

---

## 📋 Quick Reference: Agent Commands

### Common BMAD v6 Agents

```bash
/analyst          # Analysis and research
/pm               # Product requirements
/architect        # System architecture
/sm               # Scrum master (stories)
/dev              # Developer
/tea              # Test engineer/QA
/ux-designer      # User experience
/tech-writer      # Documentation
/bmad-master      # Orchestrator (helps coordinate)
```

### Typical Flow

```
/analyst → explore problem
/pm → create PRD
/architect → design system
/sm → generate stories
/dev → implement story 1
/dev → implement story 2
/dev → implement story 3
/tea → create tests
/tech-writer → document
```

### Getting Help

```
/bmad-master
"What agent should I use for [task]?"

Or:

*help
[Shows available commands and agents]
```

---

## ✅ Success Checklist

After completing your first BMAD v6 application, you should have:

### Artifacts ✅
- [ ] analysis.md (from Analyst)
- [ ] prd.md (from PM)
- [ ] architecture.md (from Architect)
- [ ] 5-6 story files (from SM)
- [ ] Working source code (from Dev)
- [ ] Test suite (from TEA)
- [ ] README.md (from Tech Writer)

### Skills ✅
- [ ] Can activate and use each agent
- [ ] Understand four-phase workflow
- [ ] Know how to reference previous artifacts
- [ ] Can implement story-by-story with Dev agent
- [ ] Can create tests with TEA agent
- [ ] Comfortable with agent collaboration

### Confidence ✅
- [ ] Could explain BMAD to someone else
- [ ] Could build another app using same pattern
- [ ] Understand when to use which agent
- [ ] Ready to try more complex projects

---

## 🎁 Bonus: BMAD v6 Advanced Features

### Once You're Comfortable

**Try these v6-specific features**:

**1. Scale Adaptation**
```
/pm --scale simple    # Bug fix level
/pm --scale feature   # Single feature
/pm --scale system    # Complete system
```

**2. Custom Agents**
```
/bmb
"Create a 'Fitness Coach' agent that helps plan workouts"
[Follow BMad Builder workflow]
```

**3. Workflow Customization**
```bash
# Edit workflow files
vim bmad/_cfg/agents/dev-customize.md

# Add your preferences:
"Always use type hints"
"Prefer functional programming"
"Add comprehensive docstrings"
```

**4. Multi-Module Projects**
```
# Use different BMAD modules
/cis    # Creative Intelligence for brainstorming
/bmm    # Method for development
/bmb    # Builder for custom agents
```

---

## 🌟 Why This Approach Works

### BMAD v6 Alpha Advantages for Home Learning

**vs Manual Prompting**:
- ✅ Structured workflows (not ad-hoc)
- ✅ Agent specialization (better outputs)
- ✅ Artifact preservation (context maintained)
- ✅ Professional standards (built-in quality)

**vs Enterprise Tools** (that you don't have access to):
- ✅ Free to install
- ✅ Same methodology
- ✅ Same agent concepts
- ✅ Transferable skills

**vs Classroom Exercises**:
- ✅ YOUR projects, YOUR pace
- ✅ Unlimited practice time
- ✅ Safe to experiment and fail
- ✅ Build real tools you'll use

---

## 🚀 Start Right Now

### 15-Minute Quick Start

```bash
# 1. Install (5 mins)
mkdir my-first-bmad && cd my-first-bmad
npx bmad-method@alpha install

# 2. Open in IDE (1 min)
code .

# 3. Try your first agent (5 mins)
[In AI assistant]
/analyst
"Tell me about yourself and what you can help with"

# 4. Start a project (4 mins)
/pm
"Create quick PRD for 'Hello World' task manager - just add and list tasks"
```

**Done!** You've used BMAD v6.

**Next**: Follow the complete Task Manager walkthrough above.

---

## 📖 Additional Resources

### After Installation

**Read**:
- `bmad/bmm/README.md` - Complete user guide
- `bmad/bmm/workflows/` - See all 34 workflow templates
- `bmad/_cfg/README.md` - Customization guide

**Try**:
- Each agent once to see their personality
- Different workflow scales
- Customizing agent behavior

**Join**:
- BMAD Discord community (link in GitHub README)
- Share your projects
- Learn from others
- Get help when stuck

---

## 🎯 Your Practice Goal

### In 4 Weeks

**Complete**:
- 4-6 applications using BMAD v6
- At least one from each phase variation
- One custom agent created

**Achieve**:
- Natural workflow execution
- Confidence with all 19 agents
- Understanding of artifact chaining
- Ability to choose appropriate scale

**Be Ready**:
- To apply BMAD at work (when access granted)
- To onboard teammates
- To contribute to BMAD community
- To tackle complex projects

---

**Your first BMAD v6 project awaits!**

```bash
npx bmad-method@alpha install
```

**Then build the Task Manager following this walkthrough!** 🚀

**Welcome to the BMAD Method!** 🎓
