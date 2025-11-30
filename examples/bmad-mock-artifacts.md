# Mock BMAD Artifacts - Task Manager Example
# This demonstrates what students would see after BMAD workflow

## bmad/analysis.md (Created by Analyst Agent)

# Task Manager Analysis

## Problem Statement
Need a simple way to track daily tasks without complexity of enterprise tools.

## User Needs
- Quick task entry (minimal friction)
- Clear view of what to do today
- Priority-based organization
- Simple completion tracking

## Feature Exploration
Must-have:
- Add task (title, priority, due date optional)
- List tasks (sorted by priority)
- Mark complete
- Simple storage (JSON file)

Nice-to-have (defer):
- Tags
- Recurring tasks
- Sync across devices

## Technology Recommendation
- Python CLI (familiar, quick to build)
- JSON storage (simple, human-readable)
- No database (overkill for personal use)

## Next Steps
→ PM Agent should create PRD focusing on must-haves only

---

## bmad/prd.md (Created by PM Agent)

# Product Requirements Document: Task Manager

## Product Overview
Simple CLI task manager for personal daily task tracking.

## User Stories

### Story 1: Add Task
**As a** user
**I want to** add tasks with title and priority
**So that** I can capture what needs to be done

**Acceptance Criteria**:
- GIVEN I run `task add "Buy groceries" --priority high`
- WHEN the command executes
- THEN task is saved to tasks.json
- AND I see confirmation: "Task added: Buy groceries [HIGH]"
- AND task has unique ID and timestamp

### Story 2: List Tasks
**As a** user
**I want to** see all pending tasks sorted by priority
**So that** I know what to work on

**Acceptance Criteria**:
- GIVEN I have tasks with mixed priorities
- WHEN I run `task list`
- THEN tasks are displayed high → medium → low
- AND completed tasks are not shown
- AND display shows: ID, title, priority, due date

### Story 3: Complete Task
**As a** user
**I want to** mark tasks complete
**So that** they don't clutter my list

**Acceptance Criteria**:
- GIVEN I have task with ID 5
- WHEN I run `task complete 5`
- THEN task status changes to completed
- AND task no longer appears in `task list`
- AND I see confirmation message

[Additional stories 4-6 for due dates, priority editing, deletion]

## Success Metrics
- Can add task in < 10 seconds
- View today's tasks at a glance
- 100% of tasks tracked that would otherwise be forgotten

---

## bmad/architecture.md (Created by Architect Agent)

# Task Manager Architecture

## System Overview
Single-user CLI application with JSON file persistence.

## Technology Stack
- **Language**: Python 3.8+
- **CLI**: argparse (standard library)
- **Storage**: JSON file (tasks.json)
- **Dependencies**: None (pure standard library)

## Data Model

```python
Task = {
    "id": int,          # Auto-increment
    "title": str,       # Required
    "priority": str,    # "high" | "medium" | "low"
    "status": str,      # "pending" | "completed"
    "due_date": str,    # ISO format, optional
    "created_at": str,  # ISO format timestamp
    "completed_at": str # ISO format, null if pending
}
```

## File Structure
```
src/
├── task_manager.py  # Main CLI entry point
├── models.py        # Task class definition
├── storage.py       # JSON file operations
└── utils.py         # Priority sorting, date handling
```

## Key Algorithms

**Priority Sorting**:
```
Sort order: high → medium → low
Within same priority: by due_date (earliest first)
No due date: appears after all dated tasks
```

## Error Handling
- Invalid priority: Show valid options, exit
- Invalid date format: Show format, exit
- Task not found: Clear error message
- Corrupted JSON: Backup and create new

---

## bmad/stories/story-1-task-model.md (Created by Scrum Master)

# Story 1: Task Model Implementation

## Story
**As a** developer  
**I need** a Task class  
**So that** I can represent tasks consistently

## Context from PRD
Reference: bmad/prd.md - Story 1
Reference: bmad/architecture.md - Data Model section

## Implementation Requirements

### Create: src/models.py

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional

@dataclass
class Task:
    id: int
    title: str
    priority: str  # "high", "medium", "low"
    status: str = "pending"
    due_date: Optional[str] = None
    created_at: str = ""
    completed_at: Optional[str] = None
    
    def __post_init__(self):
        if not self.created_at:
            self.created_at = datetime.now().isoformat()
        self.validate_priority()
    
    def validate_priority(self):
        valid = ["high", "medium", "low"]
        if self.priority not in valid:
            raise ValueError(f"Priority must be one of {valid}")
    
    def complete(self):
        self.status = "completed"
        self.completed_at = datetime.now().isoformat()
    
    def to_dict(self):
        return {
            "id": self.id,
            "title": self.title,
            "priority": self.priority,
            "status": self.status,
            "due_date": self.due_date,
            "created_at": self.created_at,
            "completed_at": self.completed_at
        }
```

### Acceptance Criteria
- [ ] Task class has all required fields
- [ ] Priority validation works (only allows high/medium/low)
- [ ] Created_at auto-populated with timestamp
- [ ] complete() method updates status and timestamp
- [ ] to_dict() returns proper JSON-serializable dict

### Testing Guidance
- Test priority validation with invalid values
- Test task creation with minimal fields
- Test complete() method updates
- Test to_dict() produces correct structure

## Definition of Done
- Code implemented as specified
- Self-test passed (create task, validate, complete)
- Ready for Story 2 (storage integration)

[SM creates 5-6 similar detailed story files]

---

## src/models.py (Created by Developer Agent from Story 1)

[Code implementation would go here - generated by Dev agent]

---

## tests/test_models.py (Created by Test Engineer Agent)

```python
import pytest
from src.models import Task
from datetime import datetime

def test_create_task_with_required_fields():
    task = Task(id=1, title="Test task", priority="high")
    assert task.title == "Test task"
    assert task.priority == "high"
    assert task.status == "pending"
    assert task.created_at != ""

def test_priority_validation():
    with pytest.raises(ValueError):
        Task(id=1, title="Test", priority="invalid")

def test_complete_task():
    task = Task(id=1, title="Test", priority="medium")
    task.complete()
    assert task.status == "completed"
    assert task.completed_at is not None

def test_to_dict():
    task = Task(id=1, title="Test", priority="low")
    d = task.to_dict()
    assert d["id"] == 1
    assert d["title"] == "Test"
    assert isinstance(d, dict)

[TEA creates 10-15 more tests]
```
