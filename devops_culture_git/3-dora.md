# DORA metrics quiz

**Q1.**
- **Deployment frequency**: how often the team successfully deploys to production.
- **Lead time for changes**: the time it takes for a committed change to reach production.
- **Change failure rate**: the percentage of deployments that cause a failure in production (incident, rollback, hotfix).
- **Time to restore service (MTTR)**: how long it takes to restore service after a production incident.

**Q2.** Deployment frequency is poor (once a quarter is a low performer level).

**Q3.** Lead time for changes improves.

**Q4.** It is the change failure rate, here 25%. A high value is bad: it means many deployments break production.

**Q5.** CALMS = Culture, Automation, Lean, Measurement, Sharing.

**Q6.** False. Elite teams deploy **more** often, in **small** batches. Small changes are easier to review, test and roll back, so they are both faster and safer: elite teams score well on throughput and stability at the same time.

**Q7.** (b) Monitoring and alerting plus automated rollback: problems are detected quickly and fixed by going back to the last good version, which cuts restore time. Manual approvals and monthly batches slow everything down and make each failure bigger.

**Q8.**
- **Throughput** (speed): deployment frequency and lead time for changes.
- **Stability** (reliability): change failure rate and time to restore service (MTTR).

**Q9.** Because incidents are almost always caused by the system (missing tests, manual steps, no alerting), not by one bad person. Without blame, people share facts honestly and quickly, so the team finds the real root causes and fixes the process so the same mistake cannot slip through again. Blame makes people hide information, which makes the next incident worse.
