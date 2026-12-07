# Submission

Fork URL: https://github.com/ahtamsultonov/devops-lab-sprint-planning 

## Files to commit

- [x] `sprint-plan.md`: your sprint plan, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. What was your capacity in story points and how did you calculate it? Why not simply commit to the biggest number the stakeholder asked for?

**Your answer:**

Our sprint capacity is approximately 31 story points, calculated using the average completed velocity of the last three sprints:

(31 + 28 + 34) / 3 = 31 points.

We should not commit to the stakeholder's requested 60 points because historical data shows the team consistently completes around 31 points per sprint. Committing to 60 would create an unrealistic commitment and increase the risk of unfinished work.

### Q2. Which stories did you leave out, and how would you explain that to the stakeholder in two sentences each? Which one hurt most?

**Your answer:**

- S21 – Paid plan billing: This has significant business value, but it is a large, high-risk 13-point story that depends on S20. We should establish secure authentication before introducing billing. 
- S20 – Authentication with API keys: This is valuable but has high implementation risk and requires careful security validation. We should plan it separately rather than rush security-sensitive work.
- S24 – Accessibility review: Accessibility is important, but we are prioritizing the current sprint's higher-value deliverables. We should schedule this review soon rather than leave it indefinitely.
- S19 – Bulk import of links from CSV: This feature is useful for customers managing many links, but it has lower priority than the current reliability and product improvements. We can schedule it in a future sprint.
- S17 – Deploy to production from CI: We first need to establish the CI pipeline through S16. We will consider production deployment once automated linting and tests are working reliably.
- S13 – QR code for each short link: QR codes would improve convenience, but they are not as urgent as fixing reliability and delivering higher-value functionality. We are postponing this feature to protect sprint capacity. 
- S12 – Dark mode: This is a useful UI improvement, but it has lower business value than reliability and core product functionality. We will reconsider it in a future sprint. 
- S09 – Move link store to Redis: This is a significant 13-point, high-risk change. We need to evaluate Redis through S08 first and understand the migration risks before committing to the full implementation. 
- S06 – Click analytics CSV export: We are postponing CSV export to focus on delivering the core analytics capability. It depends on S04 and can be added once click data is reliably collected. 
- S05 – Click analytics dashboard: We are prioritizing the underlying analytics functionality first. The dashboard depends on S04, so delivering it before the data collection work is complete would create unnecessary risk 

*Paid plan billing hurt the most because it has the highest business value (10). However, its 13-point estimate, high risk, and dependency on S20 make it unsuitable for this sprint without further breakdown and preparation.*

### Q3. Paste the output of `python3 verify.py`. It must end with **ALL CHECKS PASSED**. Also include the two short answers from Part 4.

**Your answer:**

``` bash 
Akhtam@AkhtamSultonov:~/devops-lab-sprint-planning$ python3 verify.py
(capacity for this sprint: 25 points = average velocity 31 x availability 0.825)
== The plan is well formed ==
PASS  sprint-plan.md has a '## Sprint backlog' with lines like '- S01 (2 pts): ...'
PASS  every story id exists in backlog.csv
PASS  no story appears twice
== The numbers ==
PASS  total points (24) do not exceed the capacity (25)
PASS  total points are at least 80% of capacity (>= 20)
PASS  no unsplit story is larger than 8 points (13-point stories must be sliced)
PASS  whole stories use the estimate from backlog.csv
PASS  a slice is never bigger than its parent story
PASS  at most one spike
== Priorities and dependencies ==
PASS  all 'must' stories are in the sprint: S01
PASS  every story's dependency is in the sprint AND listed before it
PASS  business value delivered (55) is at least 60% of the best possible (57)
== The conversation with the team ==
PASS  a Sprint goal of 10-40 words (one outcome, not a list of ticket ids)
PASS  '## Left out' explains at least 3 stories, each with a reason of 5+ words
PASS  nothing is both in the sprint and left out
PASS  '## Definition of Done' has at least 3 bullets
PASS  '## Risks' names at least 2 risks

ALL CHECKS PASSED (17/17)
```
## Part 4 Answer: 
- Billing (S21) depends on API-key authentication (S20), which is an 8-point, high-risk story that needs proper security validation first. Billing itself is estimated at 13 points and is also high-risk, so rushing both into this sprint would threaten delivery and quality.
- Our sprint capacity is 25 points, and we have already committed to a prioritized selection of work within that limit. Dark mode (S12) has a business value of only 2, so higher-value reliability and product improvements deserve the available capacity.