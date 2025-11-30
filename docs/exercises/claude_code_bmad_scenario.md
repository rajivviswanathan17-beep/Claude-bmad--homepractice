# BMAD Scenario: Customer Feedback Automation

## The Business Problem
**Current State**: Support team manually categorizes 200+ daily feedback emails → 8-10 hrs/week  
**Goal**: Automate categorization, theme extraction, and weekly executive reporting

---

## Choose Your Persona & Workflow

### Persona 1: Product Manager
**Your Deliverable**: Executive Summary Report + Prioritization Framework

**BMAD Agents You'll Use**:
- **Analyst Agent**: Processes feedback data, identifies patterns, calculates metrics
- **Synthesizer Agent**: Aggregates insights across categories, ranks by business impact
- **Presenter Agent**: Generates executive-ready report with recommendations

**Workflow**:
```
1. Feed sample feedback → Analyst Agent
   "Analyze these 50 feedback items for themes, sentiment, urgency signals"

2. Analyst output → Synthesizer Agent  
   "Group related themes, identify top 5 issues by customer impact + frequency"

3. Synthesis → Presenter Agent
   "Create executive summary with: key metrics, priority matrix (impact/effort), 
   recommended actions for next sprint"
```

**Your Prompts to Claude Code**:
```
Create a PM workflow that:
1. Processes feedback CSVs
2. Generates priority matrix (urgent bugs vs requested features)
3. Outputs executive summary in slides format with recommendations
4. Includes data visualizations showing trends
```

---

### Persona 2: Engineering Manager
**Your Deliverable**: Technical Triage Dashboard + Resource Allocation Plan

**BMAD Agents You'll Use**:
- **Classifier Agent**: Categorizes by technical severity and component affected
- **Estimator Agent**: Assesses engineering effort required for each issue
- **Planner Agent**: Suggests sprint capacity allocation and team assignments

**Workflow**:
```
1. Feed feedback → Classifier Agent
   "Categorize by: severity (P0/P1/P2), component (API/UI/Database), 
   type (bug/tech-debt/feature)"

2. Classified items → Estimator Agent
   "Estimate effort in story points, flag dependencies, identify quick wins"

3. Estimates → Planner Agent
   "Given 3 backend engineers and 2 frontend engineers, create 2-week sprint plan 
   balancing critical bugs, tech debt, and feature work"
```

**Your Prompts to Claude Code**:
```
Create an EM workflow that:
1. Triages feedback into engineering categories with severity levels
2. Estimates effort and flags blockers
3. Generates sprint planning dashboard showing capacity allocation
4. Outputs team assignment recommendations with justification
```

---

### Persona 3: Customer Success Lead
**Your Deliverable**: Customer Impact Report + Proactive Outreach List

**BMAD Agents You'll Use**:
- **Sentiment Agent**: Detects satisfaction levels and churn risk signals
- **Pattern Agent**: Identifies customers with recurring issues
- **Recommender Agent**: Suggests proactive interventions and follow-ups

**Workflow**:
```
1. Feed feedback → Sentiment Agent
   "Analyze sentiment, detect frustration patterns, flag potential churn risks"

2. Sentiment data → Pattern Agent
   "Identify customers with 3+ complaints, recurring issue themes, 
   enterprise vs SMB patterns"

3. Patterns → Recommender Agent
   "Generate outreach list prioritized by: churn risk, revenue impact, 
   resolution feasibility. Draft personalized response templates"
```

**Your Prompts to Claude Code**:
```
Create a CS workflow that:
1. Scores feedback by sentiment and churn risk
2. Groups customers by issue patterns
3. Generates prioritized outreach list with context for each customer
4. Creates response templates addressing their specific concerns
```

---

## Exercise Instructions

**Step 1**: Choose 1-2 personas that match your role or interest

**Step 2**: Build your workflow using Claude Code (~60 mins)
- Use the agent workflow as your guide
- Translate each agent's purpose into Claude Code prompts
- Create the specified deliverable for your persona

**Step 3**: Test with realistic data
```
Generate 30 sample feedback items reflecting your persona's concerns.
Run your workflow and produce the deliverable.
```

**Step 4**: Refine based on stakeholder needs
```
Add a feature your stakeholder would request (e.g., PM wants confidence 
scores, EM wants dependency graphs, CS wants customer health scores)
```

---

## Success Outcomes by Persona

**PM**: Executive summary with actionable priorities in <5 mins  
**EM**: Sprint-ready triage with effort estimates and team assignments  
**CS**: Risk-ranked outreach list with personalized response drafts

**All Personas**: Built production-ready workflow through natural language delegation

---

**Total Time**: 60-75 mins | **Difficulty**: Intermediate | **Choose**: 1-2 personas