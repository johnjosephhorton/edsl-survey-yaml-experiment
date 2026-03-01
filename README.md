# EDSL Surveys as YAML in Git

This repo is an experiment in storing [EDSL](https://docs.expectedparrot.com/) survey objects as YAML files in git.

## Why?

EDSL surveys are Python objects. Serializing them to YAML and tracking them in git gives you:

- **Human-readable diffs** — when a question is added, removed, or changed, `git diff` shows exactly what changed in plain text.
- **Version history** — every edit to a survey is a commit with a message, author, and timestamp.
- **Code review for surveys** — collaborators can review survey changes in pull requests just like code.
- **No database required** — git is the store.

## The experiment

### Step 1: Create an example survey and commit it

```python
from edsl import Survey

s = Survey.example()
with open("survey.yml", "w") as f:
    f.write(s.to_yaml())
```

This produces a YAML file with three sections:
- `questions` — the question definitions (name, text, type, options)
- `rule_collection` — skip logic and routing rules
- `memory_plan` — which prior answers are available to later questions

### Step 2: Add a question and commit the change

```python
from edsl import Survey, QuestionFreeText

s = Survey.example()
new_q = QuestionFreeText(
    question_name="q3",
    question_text="What would improve your school experience?"
)
s = s.add_question(new_q)
with open("survey.yml", "w") as f:
    f.write(s.to_yaml())
```

### Step 3: Look at the diff

```diff
@@ questions section
+- question_name: q3
+  question_text: What would improve your school experience?
+  question_type: free_text

@@ rule_collection section
-  num_questions: 3
+  num_questions: 4
+  - before_rule: false
+    current_q: 3
+    expression: 'True'
+    next_q: 4
+    priority: -1
```

The diff is clean and reviewable. You can see at a glance: one free-text question was appended, the question count incremented, and a default routing rule was added.

## Roundtripping

You can load the YAML back into an EDSL Survey object:

```python
from edsl import Survey

s = Survey.from_yaml("survey.yml")
```

This means the YAML file is the source of truth, and you can always reconstruct the Python object from it.
