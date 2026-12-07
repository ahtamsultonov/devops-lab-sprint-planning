# My notes on the sprint plan
This document explains the decisions behind `sprint-plan.md` and how I calculated the numbers.

## Reading the backlog
- The backlog contains 24 stories with a combined estimate of 116 story points.
- The team typically completes around 31 points per sprint. At this rate, delivering all 116 points would take almost four sprints. Therefore, the entire launch scope cannot realistically fit into one sprint.
- The bug stories are S01, S14 and S23.
- S01 is the only mandatory story. It addresses a production issue where short links return a 500 error when the URL contains a trailing space. Since this issue has been affecting users since Friday, it should be handled first.
- The dependencies are: S04 → S05 and S06, S08 → S09, S16 → S17, S02 → S18, and S20 → S21.
- The high-risk stories are S09, S20 and S21.
- S09 and S21 are estimated at 13 points each. Such large estimates suggest considerable complexity and uncertainty, meaning the team needs a better understanding of these stories before implementation.

## Prediction
- In the previous three sprints, the committed and completed points were 34 versus 31, 32 versus 28, and 36 versus 34.
- The team completed approximately 90% of its commitments in each sprint, delivering between 28 and 34 points.
- Based on this history, even if we committed to the stakeholder's requested 60 points, we would probably deliver only around 31 points.

## Capacity
- **Average velocity:** (31 + 28 + 34) / 3 = 93 / 3 = 31 points. I used completed points rather than committed points because completed work reflects the team's actual delivery.
- **Available days:** Maya has 7 days, Priya 10, Tomas 10 and Sam 6, giving us 33 available days out of 40.
- **Availability ratio:** 33 / 40 = 0.825, or 82.5%.
- **Sprint capacity:** 31 × 0.825 = 25.575, rounded down to 25 points.
- **Commitment range:** Since the minimum is 80% of capacity, the sprint plan must contain between 20 and 25 points.

## Selecting the stories
- I used the prioritization approach described in the README: select the mandatory story first, then consider the remaining stories according to value per point while respecting dependencies.
- **Value per point** is calculated by dividing business value by story points. It helps identify which stories provide the greatest value relative to their estimated effort.
- I kept a running total of story points to ensure the plan never exceeded the 25-point capacity.

Story selection:

- **S01:** Business value 10 / 2 points = 5.0. It is mandatory, so it comes first. Running total: 0 + 2 = 2.
- **S23:** Business value 3 / 1 point = 3.0. Running total: 2 + 1 = 3.
- **S10:** Business value 5 / 2 points = 2.5. Running total: 3 + 2 = 5.
- **S14:** Business value 7 / 3 points = 2.33. Running total: 5 + 3 = 8.
- **S08:** Business value 6 / 3 points = 2.0. This is the only spike included in the plan. Running total: 8 + 3 = 11.
- **S11:** Business value 6 / 3 points = 2.0. Running total: 11 + 3 = 14.
- **S15:** Business value 6 / 3 points = 2.0. Running total: 14 + 3 = 17.
- **S02:** Business value 9 / 5 points = 1.8. Running total: 17 + 5 = 22.
- **S06 was skipped:** It requires S04 (8 points) first. Adding both S04 and S06 would bring the total to 33 points, exceeding capacity.
- **S16 was skipped:** Adding its 5 points would increase the total from 22 to 27, which is above capacity.
- **S17 was skipped:** It depends on S16, which is not included in this sprint.
- **S22:** Business value 3 / 2 points = 1.5. Running total: 22 + 2 = 24.

The final plan contains 24 points, representing 96% of our available capacity. Only one point remains, and S23, the one-point story, is already included.

I also considered an alternative plan that replaced S23, S08 and S22 with S16 (CI pipeline). That option also satisfies the checker, but I chose the current selection because it follows the prioritization method more consistently.

## Sprint goal
- S01, S14 and S23 address defects that directly affect customers.
- S02 introduces custom aliases, giving customers more flexibility when creating short links.
- S10, S11, S15, S22 and the S08 investigation improve operational visibility, maintainability and developer workflows.
- The sprint goal combines these outcomes into one sentence without mentioning individual ticket IDs. It contains 25 words, within the required 10–40-word limit.

## Left out
- **S16:** Its 5 points would increase the current total from 24 to 29, exceeding our capacity.
- **S21:** Billing requires S20 first. Together, authentication and billing represent 21 high-risk points, which would consume almost the entire sprint.
- **S20:** API-key authentication is an 8-point, high-risk story that cannot fit into the remaining capacity.
- **S09:** Moving the link store to Redis is a 13-point, high-risk task. The S08 investigation will help us understand and break it down for a future sprint.
- **S12:** Dark mode has a business value of only 2 for 3 points of effort, giving it the lowest value-per-point ratio in the backlog.

The most difficult exclusion is S21 (Paid plan billing) because it directly supports the company's revenue objectives.

## Answers for the product owner

- **Billing:** Billing depends on API-key authentication, and delivering both would involve 21 high-risk points. We should first resolve the critical production bug and deliver custom aliases, then plan authentication and billing for a future sprint.
- **Dark mode:** Our current commitment is already 24 out of 25 available points, so adding another 3 points would exceed capacity. It also offers the lowest business value relative to its effort, making other stories a better use of the team's time.

## Result
- Running `python3 verify.py` confirms that all 17 checks pass.
- The final sprint commitment is 24 points, delivering a business value of 55 against the best possible value of 57.