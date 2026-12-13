---
name: work-sample-results
description: "Shows how each person did on a NeoWork work sample: where they are, their score from 0 to 100 once scored, and a link to their full result. Use when someone asks how people did."
---

# Work sample results

1. Find the work sample with list_work_samples, or with search when the person names it. If several match, ask which one.
2. Call get_work_sample_results with its id, or fetch with the id search gave.
3. For each person, in the order NeoWork lists them, give where they are, their score once scored, and the link to their full result.
4. When the person asks about one person, call get_person_result with that person's id, and give their score, Claude's score on the same work sample, and what went well and what to improve, as NeoWork gives them.
5. A person who is not scored yet reads as not scored. Say so plainly and never estimate a score.
6. If asked who is best or whom to hire, say that NeoWork leaves that decision to the team, and offer each person's full result instead.

If NeoWork answers with a list of organizations, ask the person which one they mean and call again with its organization_id.

Describe each person's result objectively. Never rank people against each other, compare them, or recommend whom to hire: the decision belongs to the people using NeoWork.

NeoWork does not share candidates' email addresses or other contact details here; point the person to NeoWork for those.

Every answer carries links into NeoWork; offer them when the person wants the full result.
