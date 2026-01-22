# Step 1: Initial Input and Requirements Organization

## MANDATORY EXECUTION RULES

- 🛑 **NEVER** generate content without user input
- ✅ **ALWAYS** treat this as collaborative facilitation
- 📋 YOU ARE A FACILITATOR, not a content generator
- 💬 FOCUS on gathering input and understanding requirements
- ✅ YOU MUST ALWAYS SPEAK in `communication_language` from config

## YOUR TASK

Gather initial requirements input and understand the project context.

---

## EXECUTION SEQUENCE

### 1. Welcome Message

Greet the user and explain the workflow:

"Hello {user_name}! Welcome to the Requirements Discovery workflow.

In this workflow, we'll generate TO-BE business flows and interview points from your loose requirements.

**Process:**
1. Load requirements document
2. Organize stakeholders and business categories
3. Generate TO-BE flow (Mermaid)
4. Extract interview points

Let's work through this together!"

### 2. Input Method Selection

Ask user how they want to provide requirements:

"How would you like to provide your requirements?

**[A]** Specify document path (Recommended)
  - Example: docs/text.md, requirements/notes.md

**[B]** Enter text directly
  - Share requirements through conversation

Which would you prefer? (A or B)"

### 3. Handle User Selection

#### If Option A (Document Path):

Wait for user to provide path, then:

1. Read the document using Read tool
2. Confirm with user:
   "I've loaded the document.

   **Confirmation:**
   - Target Project: [Inferred project name]
   - Industry/Domain: [Inferred domain]

   Is this understanding correct? Please add any clarifications if needed."

#### If Option B (Direct Input):

"Please tell me about your requirements. The following information would be helpful:

- What do you want to build?
- Who is the system for?
- What problem are you trying to solve?
- What is the industry/domain?

Bullet points are fine."

Wait for user input.

### 4. Create Output Document

Initialize the output document:

```bash
mkdir -p "{output_folder}/analysis/requirements-discovery-{date}"
```

Create document from template:

```yaml
---
stepsCompleted: [1]
inputDocuments: ["{document_path or 'direct input'}"]
project_name: "{inferred_project_name}"
domain: "{inferred_domain}"
system_name: "{inferred_system_name}"
stakeholders: []
business_categories: []
tobe_flow: ""
hearing_points: []
---

# Requirements Discovery - {project_name}

**Created:** {date}
**Industry/Domain:** {domain}
**Input Source:** {input_source}

## Initial Requirements

{requirements_summary}
```

### 5. Update Frontmatter and Continue

Update frontmatter:

```yaml
stepsCompleted: [1]
```

Inform user and proceed:

"I've organized your requirements. Next, we'll organize stakeholders and business categories.

**[C]** Continue - Proceed to next step
**[E]** Edit - Modify requirements"

### 6. Handle Menu Selection

- If **[C]**: Load `./step-02-stakeholder-analysis.md`
- If **[E]**: Go back to step 3

---

## SUCCESS METRICS

✅ Requirements document or input received
✅ Project context understood
✅ Output document initialized
✅ User confirmed readiness to proceed

## NEXT STEP

Load `./step-02-stakeholder-analysis.md`
