# BMAD v6 Alpha Home Practice Guide

## For Students Without Enterprise Access

You've learned about BMAD workflows in training, but can't practice with enterprise tools during work hours. **Good news**: BMAD v6 Alpha is free and available for personal use!

---

## 🎯 What is BMAD v6 Alpha?

**BMAD Method** = Breakthrough Method for Agile AI-Driven Development

A complete framework with **19 specialized AI agents** that work together through structured workflows:
- **Analyst** - Research and exploration
- **PM** - Product requirements and user stories
- **Architect** - System design and technical decisions
- **Developer** - Code implementation
- **QA/Test Engineer** - Testing and quality
- **UX Designer** - User experience
- **Tech Writer** - Documentation
- And 12 more specialized agents!

**v6 Alpha Features**:
- ✅ Scale-adaptive (adjusts from simple bugs to enterprise systems)
- ✅ Four-phase workflow: Analysis → Planning → Solutioning → Implementation
- ✅ Works with Claude, ChatGPT, and other LLMs
- ✅ Free to install and use personally
- ✅ No enterprise access needed

---

## 🚀 Quick Setup (5 minutes)

### Prerequisites for Home Practice

**Required**:

**1. Node.js and npm**
- Download from: https://nodejs.org (choose LTS version)
- Version needed: 14 or higher
- Verify installation: `node --version` and `npm --version`
- Why needed: To install BMAD package

**2. Internet Connection**
- Required for: Initial BMAD installation (one-time, ~50MB download)
- Optional after: Most practice can be done offline
- Note: Installation downloads BMAD framework and dependencies

**3. Python 3.8 or Higher**
- Download from: https://python.org
- Verify: `python3 --version`
- Why needed: For building the practice applications

**4. Code Editor**
- Recommended: VS Code (free from code.visualstudio.com)
- Alternatives: Any editor works fine
- Bonus: IDE with AI integration (Cursor, Continue, etc.) for best experience

**5. AI Assistant Access**
- **Best**: AI-integrated IDE (Claude Code, Cursor, Continue)
- **Good**: claude.ai web interface (free tier available)
- **Works**: ChatGPT or other AI chat interfaces

**Optional (Enhances Learning)**:
- Git (for version control and sharing)
- GitHub account (for showcasing projects)
- Discord account (for BMAD community support)

### Install BMAD v6 Alpha

```bash
# Install Node.js first (if you don't have it)
# Download from: nodejs.org

# Install BMAD v6 Alpha globally
npm install -g bmad-method@alpha

# Or install in your project
cd your-project-folder
npx bmad-method@alpha install
```

**That's it!** You now have the complete BMAD framework with all 19 agents.

### Don't Have an AI-Integrated IDE?

**No problem!** You can still learn BMAD workflows:

**Option 1: Use claude.ai Web Interface** (Recommended)
1. Install BMAD: `npx bmad-method@alpha install`
2. Open workflow files in your editor: `bmad/bmm/workflows/`
3. Read the workflow instructions for each agent
4. Open claude.ai in your browser
5. Copy workflow prompts to claude.ai, adapting for each agent role
6. Save claude.ai's outputs to the appropriate bmad/ files manually

**Option 2: Use ChatGPT**
- Same approach as claude.ai
- Adapt workflow prompts for ChatGPT's interface
- Save artifacts manually to bmad/ files

**Option 3: Text Editor + AI Chat**
- Use any text editor (VS Code, Sublime, even Notepad!)
- Have claude.ai or ChatGPT in separate browser tab
- Follow workflows, copy outputs to files
- Manual but effective!

**The BMAD methodology works regardless of tooling - you're learning the workflow patterns!**

### What Gets Installed

```
your-project/
└── bmad/
    ├── core/           # Core framework
    ├── bmm/            # BMad Method (12 agents, 34 workflows)
    ├── bmb/            # BMad Builder (create custom agents)
    ├── cis/            # Creative Intelligence Suite
    └── _cfg/           # Your customizations
        └── agents/     # Customize agent behavior
```

### Verify Installation

```bash
# In your IDE (VS Code, Cursor, etc.) with Claude or AI assistant
# Type the slash command:
/analyst

# Or in supported IDEs:
*analyst

# You should see the Analyst agent activate!
```

---

## 🎓 Your Learning Philosophy

### Permission to Explore

**This Is YOUR Safe Space**:
- ✅ Experiment freely - no work consequences
- ✅ Make mistakes - that's how you learn
- ✅ Try different approaches - find your style
- ✅ Follow curiosity - interest drives learning
- ✅ Go slow or fast - your pace matters
- ✅ Build weird stuff - creativity teaches too

**Guardrails for Success**:
- Start with simple projects (build confidence)
- Follow BMAD workflows deliberately (not just outputs)
- Document what you learn (reflection = growth)
- It's okay to abandon projects (extract learning and move on)
- Gradually increase complexity (don't jump to advanced)

---

## 📚 BMAD v6 Workflow You'll Practice

### The Four Phases

```
Phase 1: ANALYSIS (Optional)
   └─ Analyst agent helps research and explore

Phase 2: PLANNING
   ├─ Analyst creates brief
   ├─ PM creates PRD (Product Requirements Document)
   └─ Architect creates technical design

Phase 3: SOLUTIONING
   ├─ Architect finalizes architecture
   ├─ UX Designer creates user experience
   └─ Tech Writer outlines documentation

Phase 4: IMPLEMENTATION
   ├─ Scrum Master creates detailed stories
   ├─ Developer implements features
   ├─ QA/Test Engineer validates quality
   └─ Tech Writer completes documentation
```

**What You'll Learn**: How to orchestrate multiple AI agents to deliver complete features.

---

## 🏠 5 SAMPLE APPLICATIONS (No Dependencies!)

These are specifically designed for BMAD v6 Alpha practice at home with minimal external dependencies.

---

## APPLICATION 1: Personal Task Manager ⭐

**Perfect First Project!**

### What You'll Build
Simple task manager with smart prioritization - no database needed, just JSON files.

### Time: 2-3 hours
### Dependencies: Python 3.11+ (that's it!)
### BMAD Workflow: Full four-phase practice

### Phase 1: Analysis (15 mins)

**Activate Analyst Agent in Your IDE**:
```
/analyst

[When Analyst activates, say:]

"I want to build a personal task manager. Help me explore:
- What features would make it actually useful for me?
- How should prioritization work?
- What's the simplest data storage approach?

Use your analysis workflow to help me think this through."
```

**Analyst will**:
- Ask clarifying questions
- Help you explore options
- Create analysis document

### Phase 2: Planning (30 mins)

**Activate PM Agent**:
```
/pm

"Based on the analysis, create a PRD for this task manager.

Requirements:
- Add/edit/delete tasks
- Priority levels (high/medium/low)
- Due dates
- Tags for categorization
- Daily 'top 3 tasks' suggestion
- Store in JSON files (no database)

Follow your PRD workflow."
```

**Then Activate Architect**:
```
/architect

"Given this PRD, create technical design:
- Python CLI application
- JSON file storage structure
- Module breakdown
- Key algorithms (priority calculation)

Use your architecture workflow."
```

### Phase 3: Solutioning (20 mins)

**Continue with Architect**:
```
/architect

"Finalize the architecture:
- Detailed class design
- File structure
- Data schemas
- Algorithm pseudocode for prioritization"
```

**Optional - UX Designer**:
```
/ux-designer

"Design the CLI user experience:
- Commands: add, list, complete, next
- Output formatting
- Error messages
- Help text"
```

### Phase 4: Implementation (60 mins)

**Activate Scrum Master**:
```
/sm

"Create user stories from the PRD:
- Story 1: Add task with priority and due date
- Story 2: List all tasks sorted by priority
- Story 3: 'What should I do next?' feature
- Story 4: Complete and archive tasks
- Story 5: Tag management

Generate detailed story files."
```

**Then Activate Developer**:
```
/dev

"Implement Story 1: Add task functionality

From the story file created by SM, build:
- Task class/model
- JSON storage helper
- Add task function
- Input validation

Follow the implementation workflow."
```

**Continue for each story**, then:

**Activate Test Engineer**:
```
/tea

"Create test suite:
- Unit tests for task operations
- Priority calculation tests
- Edge cases (empty list, overdue tasks)
- JSON storage tests

Use pytest."
```

### What You Get

**Files Created by BMAD Workflow**:
```
task-manager/
├── bmad/                    # BMAD framework
│   ├── analysis.md          # From Analyst
│   ├── prd.md              # From PM
│   ├── architecture.md      # From Architect
│   └── stories/            # From Scrum Master
│       ├── story-1.md
│       ├── story-2.md
│       └── ...
├── src/
│   ├── task_manager.py     # From Developer
│   ├── models.py           # From Developer
│   └── storage.py          # From Developer
├── tests/
│   └── test_tasks.py       # From Test Engineer
└── README.md               # From Tech Writer
```

**Working Application**: CLI task manager you can actually use!

### What You Learn

✅ **Complete BMAD workflow** - All four phases  
✅ **Agent orchestration** - How agents build on each other  
✅ **Structured planning** - PRD → Architecture → Stories  
✅ **Story-driven development** - SM to Dev handoff  
✅ **Quality integration** - Testing as part of workflow  

**This is the BMAD Method in action!**

---

## APPLICATION 2: Recipe Organizer ⭐

**Simple but Complete**

### What You'll Build
Store and search your favorite recipes - JSON storage, no external dependencies.

### Time: 1.5-2 hours
### Dependencies: Python only
### BMAD Focus: Abbreviated workflow practice

### Quick BMAD Workflow

```bash
# Initialize in your project
npx bmad-method@alpha install

# In your IDE with Claude/AI:
/pm
"Create PRD for recipe organizer:
- Add recipes (name, ingredients, instructions, tags)
- Search by ingredient or tag
- Scale servings
- Store in JSON
Keep it simple!"

/architect
"Design this with:
- Python classes for Recipe
- JSON storage module
- Simple CLI
- Search algorithm"

/dev
"Implement this step by step:
1. Recipe class
2. JSON storage
3. Add recipe command
4. Search function
5. Scale servings function"

/tea
"Create tests for:
- Recipe storage/retrieval
- Search accuracy
- Serving scaling math
- Edge cases"
```

### What Makes This Great

- **Faster than Application 1** (less scope)
- **Still full BMAD workflow** (all phases compressed)
- **Immediately useful** (store your actual recipes!)
- **No external dependencies** (pure Python + JSON)

### Your Output
- Recipe organizer you'll actually use
- Experience with compressed BMAD workflow
- Confidence in agent collaboration

---

## APPLICATION 3: Markdown Note Taker with Tags ⭐

**Zero Dependencies!**

### What You'll Build
Organized notes system - pure filesystem, no database, no libraries.

### Time: 2 hours
### Dependencies: NONE (Python standard library only!)
### BMAD Focus: Minimal setup, maximum learning

### BMAD Workflow

```bash
# In IDE:
/analyst
"I want to organize my markdown notes with tags and search.
What's the simplest approach using just filesystem?"

/pm
"Create PRD for note taker:
- Notes are .md files in folders
- YAML frontmatter for metadata (tags, date, title)
- Search notes by tag or content
- List recent notes
- Pure Python, no dependencies"

/architect
"Design with:
- Filesystem as database
- Python os/glob for file operations
- Regex for frontmatter parsing
- Simple search algorithm"

/sm
"Create stories:
- Story 1: Create note with frontmatter
- Story 2: List all notes
- Story 3: Search by tag
- Story 4: Full-text search
- Story 5: View note in terminal"

/dev
"Implement each story..."

/tea
"Test:
- Note creation
- Frontmatter parsing
- Search accuracy
- Edge cases (empty notes, special chars)"
```

### Why This is Perfect for Learning

✅ **No install friction** - Python standard library only  
✅ **No database complexity** - Just files  
✅ **No external APIs** - Completely self-contained  
✅ **Immediately useful** - Take actual notes with it  
✅ **Pure BMAD practice** - Focus on workflow, not dependencies  

### Your Output
- Working note-taking system
- Understanding of file-based storage
- Clean BMAD workflow experience

---

## APPLICATION 4: Code Snippet Manager (Web UI) ⭐⭐

**Single HTML File - No Build Tools!**

### What You'll Build
Code snippet library with syntax highlighting - single HTML file you can open in browser.

### Time: 2 hours
### Dependencies: NONE (just a browser!)
### BMAD Focus: Frontend development with zero setup

### BMAD Workflow

```bash
/pm
"Create PRD for code snippet manager as single HTML file:
- Store snippets in localStorage (browser)
- Add/edit/delete snippets
- Tag-based organization
- Syntax highlighting (use highlight.js from CDN)
- Search by tag or keyword
- Export/import as JSON
- No build tools, no npm, single .html file"

/architect
"Design as:
- Single index.html file
- Vanilla JavaScript (no frameworks)
- CSS Grid layout
- highlight.js from CDN for syntax highlighting
- localStorage for persistence"

/ux-designer
"Design UI:
- Split layout: snippet list left, editor right
- Tag chips for filtering
- Search bar at top
- Add/Edit modal
- Clean, modern design with CSS"

/dev
"Create index.html with:
- HTML structure
- CSS styling (embedded)
- JavaScript (embedded)
- localStorage CRUD operations
- Syntax highlighting integration
- Seed with 10 useful snippets"

/tea
"Create test plan:
- Manual test cases (no test framework for single HTML)
- Test scenarios for:
  - Add/edit/delete
  - Search and filter
  - localStorage persistence
  - Export/import
  - Browser compatibility"
```

### What You Get

**Single File**: `index.html` (open in any browser!)

**Features**:
- ✅ Full snippet manager
- ✅ Syntax highlighting
- ✅ Persistent storage
- ✅ Import/export
- ✅ Zero dependencies
- ✅ Works offline

### Why This Rocks

**Zero friction**:
- No npm install
- No build process
- No server needed
- Just open the HTML file!

**Full BMAD workflow**:
- Still uses PM, Architect, UX, Dev, QA agents
- Real planning artifacts generated
- Complete implementation
- Just simpler tech stack

---

## APPLICATION 5: Daily Journal CLI ⭐

**Perfect for Workflow Mastery**

### What You'll Build
Command-line journal with mood tracking and insights.

### Time: 2 hours
### Dependencies: Python + one library (rich for pretty CLI)
### BMAD Focus: Complete workflow mastery

### Full BMAD Workflow Practice

```bash
# Phase 1: ANALYSIS
/analyst
"Help me analyze: What makes a good daily journal?
- What should I track?
- What insights would be valuable?
- How to keep it simple but useful?

Use brainstorming workflow."

# Phase 2: PLANNING
/pm
"Create PRD for daily journal CLI:

Core features:
- Write daily entries
- Mood rating (1-10)
- Tags (work, personal, health, etc.)
- View past entries
- Search entries
- Weekly summary

Use your PRD creation workflow."

/architect
"Create technical design:
- Python CLI with rich library (for colors/formatting)
- SQLite for storage (simple)
- Entry model (date, text, mood, tags)
- Command structure: journal add, journal view, journal search
- Weekly summary algorithm

Follow architecture workflow."

# Phase 3: SOLUTIONING
/architect
"Finalize architecture with detailed:
- Class design
- Database schema
- CLI command mapping
- Summary calculation logic"

/ux-designer
"Design CLI experience:
- Command structure and aliases
- Output formatting (tables, colors)
- Entry display format
- Error messages
- Help text"

# Phase 4: IMPLEMENTATION
/sm
"Generate user stories:
- Story 1: Add journal entry with mood
- Story 2: View today's entry
- Story 3: Search entries by tag/date
- Story 4: Weekly mood trends
- Story 5: Generate weekly summary

Create detailed story files with acceptance criteria."

/dev
"Implement Story 1 from story file:
[Dev agent implements based on story details]

[Continue for each story]"

/tea
"Create comprehensive test suite:
- Entry creation tests
- Search functionality tests
- Mood tracking accuracy
- Summary calculation tests
- CLI command parsing tests"

/tech-writer
"Create user documentation:
- Installation guide
- Command reference
- Usage examples
- Best practices for journaling"
```

### What You Experience

**Complete BMAD Lifecycle**:
1. ✅ Analysis phase (Analyst exploration)
2. ✅ Planning phase (PM PRD + Architect design)
3. ✅ Solutioning phase (finalized architecture + UX)
4. ✅ Implementation phase (SM stories → Dev code → QA tests → Docs)

**All Handoffs**:
- Analyst → PM (insights to requirements)
- PM → Architect (requirements to design)
- Architect → SM (design to stories)
- SM → Dev (stories to code)
- Dev → QA (code to tests)
- All → Tech Writer (artifacts to documentation)

**This is BMAD as intended!**

---

## 🎯 How BMAD v6 Differs from Manual Prompting

### Without BMAD (Generic AI)

```
You: "Build me a task manager"
AI: [Generates generic code]
You: [Lots of back and forth]
Result: Maybe works, inconsistent quality
```

### With BMAD v6 Agents

```
You: /pm "Create PRD for task manager with [requirements]"
PM Agent: [Follows structured PRD workflow, asks right questions]
Output: Professional PRD document

You: /architect [references PRD] "Create technical design"
Architect Agent: [Follows architecture workflow, builds on PRD]
Output: Detailed architecture document

You: /sm [references PRD + Architecture] "Generate stories"
SM Agent: [Creates detailed story files with full context]
Output: Implementation-ready stories

You: /dev [opens story file] "Implement Story 1"
Dev Agent: [Has full context from story, follows coding standards]
Output: Production-quality code aligned with architecture

You: /tea [references code] "Create tests"
QA Agent: [Follows testing workflow]
Output: Comprehensive test suite
```

**Key Difference**: 
- **Structured workflows** instead of ad-hoc prompting
- **Agent specialization** instead of generic AI
- **Artifact chaining** instead of repeated context
- **Consistency** instead of variability

---

## 🛠️ Practice Projects Tailored for BMAD v6

### Project 1: Expense Tracker (Full Workflow)

**Goal**: Practice complete Analysis → Planning → Solutioning → Implementation

**Time**: 3 hours

**BMAD Workflow**:

```bash
# 1. ANALYSIS PHASE (20 mins)
/analyst
"Let's analyze expense tracking needs:
- What categories make sense?
- Should I track against budget?
- Daily, weekly, or monthly views?
- What insights would be valuable?

Use brainstorming workflow to explore."

# Analyst creates: analysis.md with exploration results

# 2. PLANNING PHASE (40 mins)
/pm
"Create PRD for expense tracker using analysis insights:
[Copy relevant parts from analysis.md]

Generate comprehensive PRD with user stories."

# PM creates: prd.md

/architect
"Based on this PRD, design the system:
[Reference prd.md]

Tech stack: Python CLI + JSON storage
Create architecture document."

# Architect creates: architecture.md

# 3. SOLUTIONING PHASE (20 mins)
/architect
"Create detailed technical specification:
- Class diagrams
- Data models (JSON schema)
- Algorithm details (budget tracking)
- File structure"

/ux-designer
"Design CLI interaction:
- Command structure
- Output formatting
- Help system
- Examples"

# 4. IMPLEMENTATION PHASE (80 mins)
/sm
"Generate implementation stories from PRD and architecture:
[SM creates 5-7 detailed story files]"

/dev
"Implement Story 1: Add expense
[References story file with full context]"

[Continue for each story]

/tea
"Create test suite based on stories:
[References all stories]
- Test each story's acceptance criteria
- Add edge case tests
- Achieve 80%+ coverage"

/tech-writer
"Create user guide:
[References all artifacts]
- Installation
- Commands reference
- Examples
- Best practices"
```

**Your Deliverables**:

```
expense-tracker/
├── bmad/
│   ├── analysis.md
│   ├── prd.md
│   ├── architecture.md
│   ├── tech-spec.md
│   ├── ux-design.md
│   └── stories/
│       ├── story-1-add-expense.md
│       ├── story-2-list-expenses.md
│       └── ...
├── src/
│   └── expense_tracker.py
├── tests/
│   └── test_expense.py
├── data/
│   └── expenses.json
└── README.md
```

**What's Special**: You have the COMPLETE BMAD artifact trail showing how one agent's output feeds the next!

---

### Project 2: Book Reading Tracker (Abbreviated Workflow)

**Goal**: Practice key phases quickly

**Time**: 1.5 hours

**Abbreviated BMAD**:

```bash
# Skip Analysis, go straight to Planning
/pm
"Quick PRD for book reading tracker:
- Track books (reading, read, want to read)
- Progress tracking (pages/chapters)
- Reading goals
- Notes and ratings
JSON storage, Python CLI"

/architect
"Quick architecture:
- Book model
- Progress tracking logic
- Goals calculation
- File structure"

/sm
"Generate 3-4 core stories"

/dev
[Implement stories]

/tea
[Test key functionality]
```

**Learning**: Sometimes you skip Analysis for simple projects. BMAD adapts to project scale!

---

### Project 3: Password Strength Analyzer (Single Agent Focus)

**Goal**: Practice with specific agents deeply

**Time**: 1 hour

**Security-Focused BMAD**:

```bash
# Planning
/pm
"PRD for password strength checker - security focus"

/architect
"Architecture with security considerations:
- Never log passwords
- Entropy calculation
- Common password detection
- Secure memory handling"

# Implementation - Security emphasis
/dev
"Implement with security best practices:
[Dev agent with security constraints]"

/tea
"Security-focused testing:
- Test password never appears in logs
- Test memory clearing
- Test all strength checks
- Test against known weak passwords"
```

**Learning**: How agents adapt to domain-specific concerns (security in this case).

---

### Project 4: Habit Tracker Calendar ⭐⭐

**Goal**: Practice UX-heavy workflow

**Time**: 2-3 hours

**UX-Focused BMAD**:

```bash
/pm
"PRD for daily habit tracker:
- Track multiple habits
- Visual calendar view (streak tracking)
- Habit completion each day
- Progress insights"

/architect
"Simple architecture:
- JSON storage
- Calendar generation logic
- Streak calculation"

# Heavy UX involvement
/ux-designer
"Design ASCII art calendar view:
- Month grid with habit marks
- Color coding for streaks
- Clear visual feedback
- Beautiful CLI output using rich library"

/dev
[Implement with focus on UX polish]

/tea
[Test UX elements work correctly]
```

**Learning**: UX Designer agent's role in creating beautiful, usable tools.

---

### Project 5: Personal Wiki (Multi-File Project)

**Goal**: Practice larger-scale BMAD

**Time**: 3-4 hours

**Full-Scale BMAD**:

```bash
# Analysis Phase - More extensive
/analyst
"Analyze personal wiki needs:
- What features from Notion/Obsidian do I want?
- How to organize information?
- What makes a wiki actually usable?

Deep exploration please."

# Planning - Comprehensive
/pm
"Comprehensive PRD for personal wiki:
- Markdown pages with backlinks
- Tag system
- Search across all pages
- Daily notes
- Templates
- Graph view of connections"

/architect
"Full architecture for:
- File structure
- Link detection and resolution
- Search indexing
- Graph generation
- Web server for viewing"

# Solutioning - Detailed
/ux-designer
"Design web interface:
- Navigation
- Editor view
- Graph visualization
- Search UI
- Mobile responsive"

# Implementation - Story by story
/sm
"Generate 10-12 stories for complete wiki"

/dev
[Implement incrementally]

/tea
[Comprehensive testing]

/tech-writer
[Complete documentation]
```

**Your Output**: Fully functional personal wiki with BMAD artifacts documenting the entire development process!

---

## 🎓 Your BMAD v6 Learning Progression

### Week 1: Foundation
**Project**: Task Manager (Application 1)
- **Goal**: Experience complete four-phase workflow
- **Focus**: Understanding how agents connect
- **Time**: 3 hours
- **Outcome**: Confidence with BMAD structure

### Week 2: Exploration
**Your Choice**:
- Recipe Organizer (faster iteration)
- Note Taker (zero dependencies)
- Book Tracker (abbreviated workflow)

- **Goal**: Find your rhythm with BMAD
- **Focus**: Trying different workflow styles
- **Time**: 1.5-2 hours
- **Outcome**: Discover what works for you

### Week 3: Specialization
**Pick Based on Interest**:
- Password Analyzer (security focus)
- Habit Tracker (UX focus)
- Your own idea!

- **Goal**: Go deeper in one area
- **Focus**: Agent specialization
- **Time**: 2-3 hours
- **Outcome**: Expertise in specific workflow

### Week 4: Integration
**Project**: Personal Wiki or your ambitious idea
- **Goal**: Handle complexity with BMAD
- **Focus**: Managing larger scope
- **Time**: 3-4 hours (can split across days)
- **Outcome**: Confidence with real-world scale

---

## 🎨 Creating Your Own Practice Projects

### Use BMAD Builder Module!

BMAD v6 includes **BMad Builder** (BMB) for creating custom workflows and agents.

**Try This**:

```bash
/bmb
"I want to create a custom agent for [your domain].

Help me design:
- Agent role and expertise
- Tools it needs
- Workflows it should follow
- How it integrates with other agents"
```

**Examples Students Have Created**:
- Fitness Coach Agent (nutrition + workout planning)
- Study Buddy Agent (learning plan creation)
- Budget Advisor Agent (financial planning)
- Garden Planner Agent (seasonal planting)

**Your Agent**:
- Whatever solves YOUR problem
- Integrates with BMAD workflow
- Teaches you agent design
- Useful beyond the exercise

---

## 📊 Tracking Your BMAD Mastery

### Your Learning Journal

For each project, document:

```markdown
# Project: [Name]
Date: [Date]

## BMAD Workflow Used
- [ ] Analysis Phase (Analyst)
- [ ] Planning Phase (PM, Architect)
- [ ] Solutioning Phase (Architect, UX, Tech Writer)
- [ ] Implementation Phase (SM, Dev, TEA, Tech Writer)

## Agents Activated
- Analyst: [Yes/No - what they helped with]
- PM: [Yes/No - PRD quality]
- Architect: [Yes/No - design clarity]
- SM: [Yes/No - story usefulness]
- Developer: [Yes/No - code quality]
- TEA: [Yes/No - test coverage]
- UX Designer: [Yes/No if used]
- Tech Writer: [Yes/No - docs quality]

## Artifacts Generated
- [ ] analysis.md
- [ ] prd.md
- [ ] architecture.md
- [ ] story files (how many: ___)
- [ ] working code
- [ ] test suite
- [ ] documentation

## Time Breakdown
- Analysis: ___ mins
- Planning: ___ mins
- Solutioning: ___ mins
- Implementation: ___ mins
- Total: ___ hours

## Key Learnings
1. [What worked well]
2. [Where I needed to guide agents]
3. [What surprised me]
4. [What I'd do differently]

## Agent Effectiveness (1-5 rating)
- PM Agent: ___/5
- Architect Agent: ___/5
- Dev Agent: ___/5
- Overall BMAD experience: ___/5

## Would I Use BMAD for This Again?
[Yes/No and why]

## Next Project Idea
[What I want to try next]
```

---

## 🎯 BMAD v6 Alpha Features to Explore

### Scale-Adaptive Intelligence

**Try This Experiment**:

Build the SAME app (task manager) at three scales:

**Scale 1: Simple Bug Fix**
```bash
/pm --scale simple
"Add a 'priority' field to tasks"
```
BMAD creates: Minimal PRD, quick architecture, 1 story

**Scale 2: Feature**
```bash
/pm --scale feature
"Add priority-based task manager"
```
BMAD creates: Standard PRD, detailed architecture, 5-7 stories

**Scale 3: System**
```bash
/pm --scale enterprise
"Build complete priority-based project management system"
```
BMAD creates: Comprehensive PRD, full architecture, 15-20 stories

**Learning**: How BMAD adapts planning depth to scope!

---

### Custom Agent Creation

**Try Creating Your Own Agent**:

```bash
/bmb
"Help me create a 'Fitness Coach' agent that:
- Analyzes workout logs
- Suggests training plans
- Tracks progress
- Gives motivational feedback

Guide me through agent creation workflow."
```

BMad Builder will help you:
- Define agent role and personality
- Specify tools and capabilities
- Create workflow structure
- Integrate with other agents

**Your Custom Agent**: Usable in future BMAD projects!

---

## 💡 BMAD-Specific Best Practices

### 1. Let Agents Guide You

**Don't**:
```
/dev
"Build everything"
```

**Do**:
```
/analyst
"Help me analyze this problem first"

[Then] /pm
"Create PRD based on analysis"

[Then] /architect
"Design based on PRD"

[Then] /sm
"Generate stories"

[Then] /dev
"Implement Story 1"
```

**Why**: Each agent adds value. Don't skip phases!

---

### 2. Reference Previous Artifacts

**Powerful Pattern**:
```
/architect
"Based on the PRD at bmad/prd.md, create technical design"

/sm
"Generate stories from:
- PRD: bmad/prd.md
- Architecture: bmad/architecture.md"

/dev
"Implement Story 1 from bmad/stories/story-1.md"
```

**Why**: Agents build on each other's work. Context matters!

---

### 3. Use Story-Driven Development

**The BMAD Way**:
```
1. SM creates detailed story files
2. Dev implements ONE story at a time
3. TEA tests that story
4. Move to next story
```

**Not**:
```
1. Build everything at once
2. Test at the end
3. Hope it all works
```

**Why**: Incremental progress, continuous validation, less debugging!

---

### 4. Customize Agents for Your Style

**BMAD v6 Lets You Customize**:

```bash
# Edit agent personality
vim bmad/_cfg/agents/dev-customize.md

Add:
"When implementing:
- Prefer functional programming
- Always add type hints
- Write docstrings
- Use Python 3.11+ features"
```

**Now Dev agent follows YOUR preferences!**

---

## 🚀 Your First BMAD v6 Session

### 30-Minute Quick Start

**Day 1: Installation + First Agent**

1. **Install BMAD** (5 mins)
```bash
mkdir my-bmad-practice
cd my-bmad-practice
npx bmad-method@alpha install
```

2. **Activate First Agent** (5 mins)
```
Open VS Code or your IDE
Open a Claude Code session or AI assistant
Type: /analyst
```

3. **Try Analysis Workflow** (20 mins)
```
/analyst
"I want to build a simple note-taking app. Help me analyze:
- What are must-have vs nice-to-have features?
- What's the simplest tech stack?
- What would make it different from existing tools?

Use your exploration workflow."
```

**What You'll See**:
- Analyst asks thoughtful questions
- Helps you explore the problem space
- Creates analysis.md document
- Recommends next steps

**Feeling**: "Wow, this is more structured than just asking AI!"

---

### Hour 1: First Complete Flow

**Continue from analysis**:

```bash
/pm
"Create PRD based on analysis at bmad/analysis.md"

[Wait for PRD]

/architect
"Create architecture based on PRD at bmad/prd.md"

[Wait for architecture]

/sm
"Generate 3 implementation stories from:
- bmad/prd.md
- bmad/architecture.md"

[Review stories]

/dev
"Implement story 1 from bmad/stories/story-1.md"
```

**After 1 hour**: You've used 5 different agents and have working code + documentation!

---

## 📚 BMAD v6 Resources for Home Learners

### Official Documentation

**BMAD GitHub**: https://github.com/bmad-code-org/BMAD-METHOD  
**v6 Alpha Docs**: https://github.com/bmad-code-org/BMAD-METHOD/tree/v6-alpha  
**User Guide**: Check bmad/bmm/ folder after installation  
**Workflows**: bmad/bmm/workflows/ has all 34 workflow templates  

### Community Support

**Discord**: BMAD Community (link in GitHub README)
- Ask questions
- Share projects
- Learn from others
- Get unstuck

**GitHub Discussions**: Q&A, ideas, show & tell

---

## ✅ Why BMAD v6 Alpha is Perfect for Home Practice

### Advantages for Personal Learning

✅ **Free to install** - No enterprise license needed  
✅ **Works with any AI** - Claude, ChatGPT, etc.  
✅ **Structured workflows** - Learn proper patterns  
✅ **All artifacts saved** - See the full development trail  
✅ **Customizable** - Make it work YOUR way  
✅ **No dependencies on work tools** - Completely independent  
✅ **Active community** - Get help when stuck  
✅ **Real methodology** - Same as enterprise would use  

### What You Can't Do (Yet)

⚠️ **v6 is Alpha** - Not production-ready for work projects  
⚠️ **Some features evolving** - Documentation still being finalized  
⚠️ **Occasional bugs** - It's alpha software  

**But for learning**: Perfect! You get to learn as the framework matures.

---

## 🎯 Your BMAD Practice Plan

### Month 1: Foundations

**Week 1**: Install + explore
- Install BMAD v6 Alpha
- Try each agent once
- Build one simple app (Application 1 or 2)
- Read through generated artifacts

**Week 2**: Full workflow
- Build Application 1 (Task Manager)
- Follow ALL four phases
- Don't skip agents
- Document everything

**Week 3**: Iterate and refine
- Build Application 3 (Note Taker)
- Try abbreviated workflow
- Compare to Week 2
- Note differences

**Week 4**: Your choice
- Build Application 5 (Journal) OR
- Create your own project idea
- Focus on smooth workflow
- Aim for quality

### Month 2: Mastery

**Week 5-6**: Complex project
- Build Personal Wiki OR
- Your ambitious idea
- Handle larger scope
- Multiple features

**Week 7**: Custom agent
- Use BMad Builder
- Create specialized agent
- For your domain/interest

**Week 8**: Reflection
- Review all projects
- Extract patterns
- Create your BMAD playbook
- Prepare to apply at work

---

## 🌟 Success Looks Like

### After 1 Month with BMAD v6

**You Can**:
- ✅ Activate and use all 19 BMAD agents appropriately
- ✅ Follow four-phase workflow naturally
- ✅ Generate professional planning artifacts (PRD, architecture, stories)
- ✅ Implement features story-by-story with Dev agent
- ✅ Create comprehensive tests with TEA agent
- ✅ Produce complete documentation
- ✅ Customize agents for your preferences
- ✅ Build real applications end-to-end

**You Have**:
- ✅ 4-6 completed projects with full BMAD artifact trails
- ✅ Understanding of when to use which agent
- ✅ Personal BMAD playbook with your learnings
- ✅ Confidence to apply at work (when you get enterprise access)
- ✅ Portfolio of BMAD-built applications

**You're Ready For**:
- ✅ Enterprise BMAD usage at work
- ✅ Training others on BMAD workflows
- ✅ Contributing to BMAD community
- ✅ Complex multi-agent projects
- ✅ Custom agent development

---

## 🚀 Getting Started TODAY

### Your First 15 Minutes

**Right now**:

1. **Install BMAD v6 Alpha** (5 mins)
```bash
mkdir my-first-bmad-project
cd my-first-bmad-project
npx bmad-method@alpha install
```

2. **Read the Welcome** (5 mins)
```bash
cat bmad/README.md
```

3. **Activate Your First Agent** (5 mins)
```
[In your IDE with AI assistant]
/analyst
"Tell me about yourself and how you can help me"
```

**That's it!** You're now using BMAD v6 Alpha!

### Your First Hour

**Build the simplest possible thing**:

```bash
/pm
"Create PRD for 'Hello World' task tracker:
- Just add tasks and list them
- That's it. Super simple."

/architect
"Quick architecture - single Python file"

/dev
"Build it - maybe 50 lines total"
```

**Goal**: See the workflow in action with minimal complexity.

**Then**: Tackle Application 1 (Task Manager) for full experience.

---

## 💬 Getting Help

### When You're Stuck

**BMAD-Specific Questions**:
- Check: `bmad/bmm/README.md` (user guide)
- Ask: In BMAD Discord community
- Search: GitHub issues and discussions

**General Development Questions**:
- Use: Claude.ai or ChatGPT
- Search: Stack Overflow
- Ask: Developer communities

**BMAD Workflow Questions**:
- Review: Workflow files in `bmad/bmm/workflows/`
- Ask: *bmad-master agent (orchestrator)
- Experiment: Try different approaches

---

## 🎁 Bonus: BMAD v6 Unique Features to Try

### 1. Workflow Visualization

```bash
/bmad-master
"Show me the visual workflow for building a web application"
```

BMAD generates SVG diagrams showing complete methodology!

### 2. Agent Collaboration

Watch agents work together:
```bash
# PM creates PRD
# Architect references PM's PRD
# SM references both
# Dev references all three

See how context flows!
```

### 3. Module System

Explore different modules:
- **BMM**: Software development
- **BMB**: Create custom agents
- **CIS**: Creative intelligence (brainstorming, problem-solving)

```bash
/bmb
"Show me how to create a custom module for [your interest]"
```

---

## ✨ Why This Approach Works

### Learning BMAD at Home Prepares You for Work

**Home Practice Teaches**:
- Agent collaboration patterns
- Workflow discipline
- Artifact-based development
- Quality standards
- Iteration strategies

**Directly Transfers to Work**:
- Same agents, same workflows
- Same artifact structure
- Same quality practices
- Just larger scale

**When You Get Work Access**:
- You're already proficient
- No learning curve
- Immediate productivity
- Can help onboard others

**ROI**: 10-20 hours of home practice = instant productivity at work

---

## 🎯 Final Thoughts

### You Have Everything You Need

**Free Tools**:
- ✅ BMAD v6 Alpha (npm install)
- ✅ VS Code or any IDE
- ✅ Claude.ai or ChatGPT for AI access
- ✅ Python (free)
- ✅ Your computer

**Complete Framework**:
- ✅ 19 specialized agents
- ✅ 34 workflows
- ✅ Four-phase methodology
- ✅ Comprehensive documentation
- ✅ Active community

**Your Commitment**:
- 2-3 hours per week
- 4-6 weeks of practice
- Deliberate workflow following
- Reflection and documentation

**Your Outcome**:
- BMAD mastery
- Real applications built
- Work-ready skills
- Career advancement

---

**Ready to start?**

```bash
npx bmad-method@alpha install
```

**Then build Application 1 (Task Manager) this week!**

**Your BMAD journey begins now.** 🚀

---

**Questions?** Join the BMAD Discord community  
**Stuck?** Check bmad/bmm/README.md user guide  
**Inspired?** Build something amazing and share it!

**Welcome to the BMAD Method!** 🎓✨

---

## 🔧 Troubleshooting & Common Issues

### Installation Problems

**Issue: "npx: command not found"**
- **Cause**: Node.js not installed
- **Fix**: Download and install from nodejs.org
- **Verify**: `node --version` should show v14 or higher

**Issue: "Installation fails with network error"**
- **Cause**: Cannot reach npm registry
- **Fix**: 
  - Check internet connection
  - Disable VPN temporarily
  - Try: `npm install -g bmad-method@alpha` instead
  - Check firewall settings

**Issue: "BMAD installed but can't find bmad/ folder"**
- **Cause**: Installed in wrong directory
- **Fix**: 
  - Check current directory: `pwd`
  - BMAD creates bmad/ in current directory
  - Navigate to project folder and re-install

### Agent Activation Issues

**Issue: "Slash command doesn't activate agent"**
- **Cause**: IDE doesn't support slash commands or wrong format
- **Fix**:
  - Try asterisk: `*analyst` instead of `/analyst`
  - Try @mention: `@analyst`
  - Check your AI tool's command format
  - Alternative: Use claude.ai web and act as agent manually

**Issue: "Agent doesn't follow BMAD workflow"**  
- **Cause**: Agent not recognizing its BMAD role
- **Fix**:
  - Be explicit: "Act as the Analyst agent from BMAD Method"
  - Add: "Follow your BMAD analysis workflow"
  - Reference workflow file: "Use the workflow from bmad/bmm/workflows/analysis/"

**Issue: "Agent created output but no file exists"**
- **Cause**: AI outputted to chat instead of saving file
- **Fix**:
  - Manually save: Copy output to appropriate file (e.g., bmad/prd.md)
  - Ask: "Please save this output to bmad/prd.md"
  - Check: bmad/ folder permissions

### Workflow Issues

**Issue: "Architect doesn't reference PM's PRD"**
- **Cause**: Agent needs explicit direction to reference artifacts
- **Fix**: 
  - State clearly: "Based on the PRD at bmad/prd.md, create architecture"
  - Copy relevant sections into prompt
  - Verify prd.md file actually exists: `cat bmad/prd.md`

**Issue: "Too many iterations needed"**
- **Cause**: Prompts lack context or specificity (normal when learning!)
- **Fix**:
  - Provide more context upfront in your prompts
  - Include examples of what you want
  - Review generated workflow files for better prompt patterns
  - Remember: This gets easier with practice!

**Issue: "Don't know which agent to use next"**
- **Cause**: Unclear on workflow progression
- **Fix**:
  - Follow standard sequence: Analyst → PM → Architect → SM → Dev → TEA
  - Ask bmad-master: `/bmad-master "What should I do next?"`
  - Check workflow diagrams in bmad/bmm/ folder

**Issue: "Project too complex, feeling overwhelmed"**
- **Cause**: Scope too ambitious for learning phase
- **Fix**:
  - Simplify: Remove features, keep MVP only
  - Switch: Try easier application (Application 3: Note Taker)
  - Pause: Take break, come back fresh
  - Remember: It's okay to not finish - extract learning and move on

### Getting Unstuck

**When You're Stuck**:
1. **Read workflow files**: `bmad/bmm/workflows/` has detailed instructions
2. **Ask bmad-master**: The orchestrator agent can guide you
3. **Check GitHub**: BMAD-METHOD repository has examples
4. **Join Discord**: BMAD community can help (link in GitHub README)
5. **Review this guide**: Re-read relevant sections
6. **Start over**: Sometimes a fresh start with new approach helps

**Remember**: Getting stuck is part of learning. Every challenge teaches you something!

---

**Welcome to the BMAD Method!** 🎓✨
