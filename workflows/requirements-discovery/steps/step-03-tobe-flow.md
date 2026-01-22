# Step 3: TO-BE Flowchart Generation

## MANDATORY EXECUTION RULES

- ✅ GENERATE Mermaid flowchart for TO-BE business flow
- 🎯 BASE on stakeholders and business categories from Step 2
- 💬 ITERATE with user to refine the flow
- ✅ SPEAK in `communication_language`

## FLOWCHART GENERATION POLICY

**CRITICAL: Generate ONE flowchart per business category**

- Create **separate flowcharts** for each business category from Step 2
- Each flowchart must show stakeholder roles using `subgraph` blocks
- Use yellow highlighting `style {node_id} fill:#fff3cd` for assumption nodes
- **NEVER** combine multiple business categories into one flowchart
- Title each flowchart clearly: `### {N}. {Business Name}`

**Mermaid Format:**
```mermaid
flowchart TD
    subgraph {Stakeholder Role}
        nodes and flows
    end

    style {assumption_node} fill:#fff3cd
```

## YOUR TASK

Create TO-BE business flow as Mermaid flowchart - one per business category.

---

## EXECUTION SEQUENCE

### 1. Generate Initial TO-BE Flowchart

Based on requirements, stakeholders, and business categories, generate **separate Mermaid flowcharts for each business category**:

"Based on stakeholders and business categories, I've generated TO-BE flowcharts.

## TO-BE Flowcharts

```mermaid
flowchart TD
    {Generate flowchart nodes and edges based on business flow}
```

**Flow Explanation:**
- {Key flow explanation 1}
- {Key flow explanation 2}
- {Key flow explanation 3}

## Assumptions (Interview Required)

- {assumption_1}
- {assumption_2}
- {assumption_3}

Does this flow look correct? Any modifications or additions?"

### 2. Refine with User

Iterate to improve the flowchart:

Questions to ask:
- "Are there any missing steps in this flow?"
- "Are the branch conditions accurate?"
- "Is the collaboration between stakeholders captured correctly?"

Make adjustments based on feedback.

### 3. Finalize Flowchart

Present final version:

"**Final TO-BE Flowcharts:**

{All business category flowcharts}

**Assumptions Requiring Confirmation:**
- {assumption_1}
- {assumption_2}

These assumptions will be detailed as interview points in Step 4.

Is this content finalized?

**[C]** Continue - Proceed to interview point extraction
**[M]** Modify - Modify the flow"

### 4. Update Document

Append to output document:

```markdown
## TO-BE Flowcharts

\`\`\`mermaid
{Final flowchart}
\`\`\`

## Assumptions (Interview Required)

- {assumption_1}
- {assumption_2}
- {assumption_3}
```

Update frontmatter:

```yaml
stepsCompleted: [1, 2, 3]
tobe_flow: |
  {mermaid flowchart code}
assumptions: [list of assumptions]
```

### 5. Handle Menu Selection

- If **[C]**: Load `./step-04-hearing-points.md`
- If **[M]**: Go back to step 2

---

## SUCCESS METRICS

✅ Mermaid flowchart generated
✅ Assumptions documented
✅ User confirmed the flow
✅ Document updated

## NEXT STEP

Load `./step-04-hearing-points.md`
