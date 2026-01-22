# BMAD toB Requirements Discovery Module

A custom BMAD module for analyzing loose requirements and generating structured TO-BE business flows with interview points for B2B products.

## Overview

This module provides a collaborative workflow that transforms vague product requirements into:
- **Stakeholder Analysis** - Identify key stakeholders, their roles, and concerns
- **Business Categories** - Organize operations into logical categories
- **TO-BE Flowcharts** - Visualize ideal business flows using Mermaid diagrams
- **Interview Points** - Generate prioritized questions to validate assumptions

## Installation

### Step 1: Clone the Repository

Clone this repository to a local folder:

```bash
git clone https://github.com/knsg16/bmad-tob-requirements.git
```

### Step 2: Install as Custom Module

#### For New Projects

Run the BMAD installer:

```bash
npx bmad-method@alpha install
```

When prompted about local custom modules, select `y` and provide the path to the cloned `tob-requirements` folder.

#### For Existing Projects

Run the installer and modify your configuration:

```bash
npx bmad-method@alpha install
```

1. Select **"Modify BMad Installation"**
2. Choose the **custom modules** option
3. Provide the path to the `tob-requirements` folder

### Step 3: Verify Installation

Confirm the module was installed by checking that the custom content appears in your project's `_bmad/` directory.

## Usage

### Start the Workflow

Run the requirements discovery workflow:

```
/requirements-discovery
```

Or invoke the domain expert agent:

```
*domain-expert
```

### Workflow Steps

1. **Initial Input** - Provide requirements via document path or direct text input
2. **Stakeholder Analysis** - Review and refine identified stakeholders and business categories
3. **TO-BE Flow Generation** - Generate Mermaid flowcharts for each business category
4. **Interview Point Extraction** - Create prioritized interview questions with pain points

### Output

The workflow generates a comprehensive document containing:
- Stakeholder table with roles and concerns
- Categorized business operations
- Mermaid flowcharts (one per business category)
- Interview points organized by priority (High/Medium/Low)

## Module Structure

```
tob-requirements/
├── module.yaml              # Module configuration
├── agents/
│   └── domain-expert.md     # Business analyst agent definition
└── workflows/
    └── requirements-discovery/
        ├── workflow.md      # Main workflow definition
        ├── steps/
        │   ├── step-01-init.md
        │   ├── step-02-stakeholder-analysis.md
        │   ├── step-03-tobe-flow.md
        │   └── step-04-hearing-points.md
        └── templates/
            ├── tobe-flow-template.md
            └── hearing-points-template.md
```

## Features

- **Industry Agnostic** - Works with any B2B product domain
- **Collaborative** - Interactive refinement at each step
- **Multi-Perspective Review** - Checks for missing categories from 5 business perspectives
- **Visual Output** - Mermaid flowcharts with assumption highlighting
- **Actionable Interview Points** - Prioritized questions with identified pain points

## License

MIT License

## Author

Yuuki Takeuchi
