# Step 2: Stakeholder and Business Category Organization

## MANDATORY EXECUTION RULES

- ✅ ANALYZE requirements to extract stakeholders and business categories
- 🎯 PROPOSE hypotheses based on domain knowledge
- 💬 COLLABORATE with user to refine
- ✅ SPEAK in `communication_language`

## YOUR TASK

Identify stakeholders and categorize business flows from requirements.

---

## EXECUTION SEQUENCE

### 1. Analyze Requirements

Based on the requirements from Step 1, analyze and propose:

"I've analyzed the requirements and organized stakeholders and business categories.

## Inferred Stakeholders

| Stakeholder | Role | Primary Concerns |
|---|---|---|
| {stakeholder_1} | {role_1} | {concern_1} |
| {stakeholder_2} | {role_2} | {concern_2} |
| {stakeholder_3} | {role_3} | {concern_3} |

## Inferred Business Categories

- **{category_1}** - {description_1}
- **{category_2}** - {description_2}
- **{category_3}** - {description_3}

Does this organization look correct? Any additions or modifications?"

### 2. Refine with User

Iterate with user to refine stakeholders and categories:

- Add missing stakeholders
- Clarify roles and concerns
- Adjust business categories
- Remove irrelevant items

### 2.5. Multi-Perspective Review (Completeness Check)

**CRITICAL: Perform multi-perspective completeness check**

After initial refinement, review from different organizational perspectives to identify missing business categories:

"I'll review the business categories and stakeholders from multiple perspectives. Please wait..."

**Execute review from these universal business perspectives:**

1. **Core Value Delivery Perspective**
   - Primary service/product delivery workflows
   - Key user journeys and touchpoints
   - Value creation and fulfillment processes
   - Quality assurance at delivery points

2. **Operational Lifecycle Perspective**
   - Onboarding and initialization flows
   - Steady-state operational processes
   - Maintenance and update cycles
   - Offboarding and data retention

3. **Exception & Edge Case Perspective**
   - Error handling and recovery
   - Escalation paths
   - Rollback and undo scenarios
   - Conflict resolution processes

4. **Integration & Data Flow Perspective**
   - External system connections
   - Data import/export requirements
   - API and webhook interactions
   - Third-party service dependencies

5. **Governance & Compliance Perspective**
   - Role-based access and permissions
   - Audit trail requirements
   - Regulatory compliance needs
   - Data privacy and security policies

**Review execution:**

For each perspective, ask:
- "From this perspective, are there any missing business categories?"
- "Do stakeholder concerns include items specific to this perspective?"

Present findings:

"**Multi-Perspective Review Results:**

The following business categories may be missing:

- [ ] {missing_category_1} - ({perspective}: {reason})
- [ ] {missing_category_2} - ({perspective}: {reason})
- [ ] {missing_category_3} - ({perspective}: {reason})

Would you like to add these, or keep the current list as is?"

Wait for user response and adjust accordingly.

### 3. Finalize and Confirm

Present final version:

"**Final Version:**

## Stakeholders

[Final stakeholder table]

## Business Categories

[Final business categories]

Is this content finalized?

**[C]** Continue - Proceed to TO-BE flow generation
**[M]** Modify - Make further changes"

### 4. Update Document

Append to output document:

```markdown
## Stakeholders

[Stakeholder table]

## Business Categories

[Business categories list]
```

Update frontmatter:

```yaml
stepsCompleted: [1, 2]
stakeholders: [list of stakeholders]
business_categories: [list of categories]
```

### 5. Handle Menu Selection

- If **[C]**: Load `./step-03-tobe-flow.md`
- If **[M]**: Go back to step 2

---

## SUCCESS METRICS

✅ Stakeholders identified with roles and concerns
✅ Business categories categorized
✅ User confirmed the structure
✅ Document updated

## NEXT STEP

Load `./step-03-tobe-flow.md`
