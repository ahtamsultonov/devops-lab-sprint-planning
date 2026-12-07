# Sprint Plan

## Capacity

- Average velocity: 31 points
- Availability: 33/40 = 82.5%
- Capacity: 31 × 0.825 = 25 points (rounded down)
- Sprint commitment target: 23 points

## Sprint goal 
Customers stop hitting errors on their short links, paying customers can create custom aliases, and the team can see and run the service more easily. 

## Sprint backlog
- S01 (2 pts): the must, a P1 bug in production since Friday, customers are hit today
- S23 (1 pt): the blank 404 page is a one point fix with the best value per point after S01
- S10 (2 pts): readiness details for the SRE team, small and cheap
- S14 (3 pts): the slow stats bug, medium risk, so we do it early in the sprint
- S08 (3 pts): the only spike, it tells us how to do the Redis move next sprint
- S11 (3 pts): structured JSON logs so we can see problems after the launch
- S15 (3 pts): Docker setup cuts onboarding from two days for new developers
- S02 (5 pts): custom aliases, the top request from paying customers
- S22 (2 pts): update the README and onboarding docs, fills the sprint to 24 points

## Left out
- S16: the CI pipeline is 5 points and would push us to 29, over our capacity of 25
- S21: billing needs S20 first and is 13 points of high risk, too big to finish safely
- S20: API keys are 8 high risk points and do not fit after the must and the bugs
- S09: Redis is 13 high risk points, the S08 spike this sprint will tell us how to slice it
- S12: dark mode has the lowest value per point in the whole backlog

## Definition of Done
- Code reviewed and approved by another developer
- Automated tests written and passing
- Deployed to staging and checked by the person who asked for it
- README or docs updated when the behaviour changes

## Risks
- Maya is out three days and Sam has four days elsewhere, so backend and devops work is tight
- The S01 fix could reveal a deeper problem in URL handling and take more than 2 points
- The S08 spike could run longer than planned, so we time-box it to its 3 points
