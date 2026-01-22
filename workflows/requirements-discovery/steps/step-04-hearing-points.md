# Step 4: Interview Point Extraction

## MANDATORY EXECUTION RULES

- ✅ EXTRACT interview points from TO-BE flow assumptions
- 🎯 IDENTIFY gaps in knowledge
- 💬 STRUCTURE by priority and target person
- ✅ SPEAK in `communication_language`

## YOUR TASK

Generate interview points to validate TO-BE flow assumptions and identify current pain points.

---

## EXECUTION SEQUENCE

### 1. Analyze Assumptions

Based on TO-BE flow from Step 3, identify what needs to be validated through interviews:

"Based on assumptions in the TO-BE flow, I've extracted interview points.

## Interview Points

### Priority: High (Must Confirm)

#### Interview Target: {target_person_1}

**Topic: {category_1}**

- [ ] {question_1}
- [ ] {question_2}
- [ ] {question_3}

**Pain Points (Current Challenges):**

- [ ] {pain_point_1}
- [ ] {pain_point_2}

---

#### Interview Target: {target_person_2}

**Topic: {category_2}**

- [ ] {question_1}
- [ ] {question_2}

**Pain Points:**

- [ ] {pain_point_1}

---

### Priority: Medium (Recommended to Confirm)

{Additional interview points}

---

### Priority: Low (Confirm if Possible)

{Optional interview points}

Are there any missing points? Any additions or modifications?"

### 2. Refine with User

Iterate to improve interview points:

- Add missing questions
- Clarify target persons
- Adjust priorities
- Add context to questions

### 3. Finalize Interview Points

Present final version:

"**Final Interview Points:**

{Final interview points structure}

What would you like to do next?

**[S]** Save - Save document and finish
**[M]** Modify - Modify interview points
**[V]** View - Review the complete document"

### 4. Handle Menu Selection

#### If [S] (Save):

**CRITICAL: Follow this exact sequence to append interview points to document**

1. **Read current document** using Read tool
2. **Prepare interview points section** in memory:
   ```markdown
   ---

   ## Interview Points

   {Final interview points with all priorities, target persons, questions, and pain points}

   ---

   ## Next Steps

   1. **Conduct Interviews** (Targets: {list of target persons})
   2. **Confirm Actual AS-IS** - Finalize current business flow based on interview results
   3. **Detail TO-BE** - Confirm assumptions and detail TO-BE flow
   4. **Proceed to PRD Workflow** - Move to requirements definition document creation
   ```

3. **Append to document** using Edit tool:
   - Find the last line of the "Assumptions (Interview Required)" section
   - Append the complete interview points section with all checkbox items, priorities, and pain points

4. **Update frontmatter** using Edit tool:
   ```yaml
   stepsCompleted: [1, 2, 3, 4]
   hearing_points: [list of interview point categories]
   status: completed
   ```

5. **Inform user**:

"Requirements Discovery workflow complete!

**Generated Document:**
`{output_folder}/analysis/requirements-discovery-{date}/requirements-discovery.md`

**Contents:**
- Stakeholder list
- Business categories
- TO-BE flowcharts (Mermaid)
- Interview points (with priorities)

Next, conduct interviews to confirm the actual AS-IS."

#### If [M] (Modify):
Go back to step 1

#### If [V] (View):
Display complete document and return to menu

---

## SUCCESS METRICS

✅ Interview points extracted with priorities
✅ Target persons identified
✅ Pain points included
✅ Document completed and saved

## WORKFLOW COMPLETE

User can now proceed with interview sessions based on the generated points.
