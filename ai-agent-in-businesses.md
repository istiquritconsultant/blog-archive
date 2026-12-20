# AI Agent in Businesses: An Evidence-Led Jeda AI Agent Team Workflow

An AI Agent in Businesses should make strategic work easier to inspect, not harder. I have spent more than 18 years working across SEO, digital growth, and go-to-market. In that work, the important question is usually not whether AI can draft a strategy memo. It is whether the person presenting the memo can explain the sources, assumptions, uncertainty, and final call.

> **Example-only disclosure:** This Starbucks case is an illustrative academic scenario. The supplied CSV is synthetic. Nothing here describes, assesses, predicts, or recommends anything about Starbucks' actual operations, strategy, financial position, or future.

## The use case

This Jeda AI workflow is for scenario planning where the source material is mixed, the implications are uncertain, and the work benefits from separate specialist roles. It uses Jeda AI Agent Team rather than a single prompt. The AI Orchestrator produces a plan first. A human reviews that plan before the work begins.

That sequence matters for business strategy, consulting, marketing planning, and business education. The output becomes a decision-support record instead of a detached answer.

## Example pack

[Download my Scenario Planning Example Pack](https://drive.proton.me/urls/DT2D4NX924#8mOcmil8oqSh)

| File | Job in Jeda AI Agent Team |
| --- | --- |
| `scenario-planning-analysis-skill.md` | Reusable analysis method for the Agents |
| `starbucks_eu_business_scenario_planning_summary.pdf` | Source for the Business Model Analyst via Document Insight |
| `starbucks_eu_scenario_planning_10k_data.csv` | Synthetic-data source for the Data Analyst via Data Insight |
| `single-agent-fields.txt` | Exact configuration fields for the Strategy Agent |
| `prompt.txt` | Project Brief task, context, and constraints |

## Build the Jeda AI Agent Team

### 1. Add the Skill

Click **AI Agents** in the left toolbar. In **Skills**, select **Upload a Skill File**, upload `scenario-planning-analysis-skill.md`, review the Markdown editor and preview, then select **Save**.

### 2. Configure the Business Model Analyst

Create a new Agent and set its role to **Business Model Analyst**. Add the Scenario Planning Analysis Skill. Under **Tools**, upload the PDF through **Document Insight** and set Web Search to **Off**. Select an AI model. Configure Temperature or Reasoning effort only if the model provides those controls. Select **Matrix** as the output.

**Command**

> Evaluate the supplied business summary. Identify the current business model, European operating exposure, stated facts, strategic decisions, assumptions, and unanswered questions. Do not add company facts that are absent from the document.

**Boundary conditions:** This is an illustrative academic scenario. Keep supplied facts, assumptions, and evidence gaps separate. Do not present scenarios as forecasts.

### 3. Configure the Data Analyst

Create a second Agent with the role **Data Analyst**. Add the same Skill. Under **Tools**, upload the CSV through **Data Insight**, set Web Search to **Off**, select an AI model, and choose **Matrix** output.

**Command**

> Analyse the supplied CSV for variables that could materially affect European store economics: revenue exposure, labour, occupancy, packaging, energy, compliance investment, retrofit needs, and licensed-partner exposure. Treat the CSV as synthetic. Separate calculated observations from assumptions and flag missing context.

### 4. Configure the Strategy Agent

Create a third Agent. Copy the Prompt, Background, Boundary Conditions, Role, Personality, and Evaluation Criteria from `single-agent-fields.txt`. Add the Skill, set Web Search to **Off**, choose an AI model, then select **Matrix** or **Text or Code** output.

The Strategy Agent should produce materially different scenarios, stress-test options, identify robust moves and contingent bets, and label risks, signposts, and triggers. It should never make a forecast look certain.

### 5. Create the Sandbox and Project Brief

Select **New Agent Team** and drag the three configured Agents into the Sandbox. Only the Agents inside that Sandbox can participate.

Open **Project Brief**. Copy `prompt.txt` into the matching Prompt, Background, and Boundary Conditions fields. Add Instructions requiring the final output to distinguish facts, synthetic data, assumptions, uncertainties, scenarios, strategic options, robust moves, contingent bets, signposts, triggers, and a conditional recommendation.

Choose the output type and destination: **Workspace** for a canvas result or **Sandbox** for a contained team result. Select **Next**.

### 6. Review the plan before execution

Select **Run**. The first Run asks the AI Orchestrator to assess the Agents, Skill, files, and requirements, then prepare a multi-step plan. The team does not execute yet.

Review the plan, assignments, and handoffs. Select **Approve** to begin. Use **Edit** to request changes or **Retry** to generate a different plan. During execution, the Sandbox shows the active handoffs and Agent status. Use **Abort** if the work needs to stop.

## Where this fits

Use this pattern when a business process has variable inputs that require interpretation. Keep stable, repeatable checks in workflow automation. For consequential recommendations, define human oversight, access permissions, escalation points, and an audit trail.

- **Consulting:** Separate document review, data review, and scenario design before a client session.
- **Strategy:** Compare choices without pretending uncertain conditions are known.
- **Marketing:** Apply the same team structure to campaign data, a positioning brief, and channel options.
- **Business education:** Let students inspect assumptions and defend their recommendation rather than reward the slickest answer.

## Before you share the output

Check that the sources are traceable, the CSV remains marked as synthetic, assumptions are visible, and a human can explain the recommendation.

Start with [Jeda AI](https://jeda.ai/?utm_source=remoteseoconsultant.medium.com&utm_medium=istiqur_blogs). For practical strategy notes, [join my newsletter](https://remotegtmmanager.com/business-strategy-newsletter/). For more on this approach, read [Strategy with AI](https://remotegtmmanager.com/strategy-with-ai/).

This is how I would use an AI Agent in Businesses.
