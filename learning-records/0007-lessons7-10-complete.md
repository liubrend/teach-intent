# Lessons 7–10 Absorbed: IDD Full Track Complete

User requested all remaining lessons in a single session. Lessons 7–10 delivered and absorbed.

**Key signals from this session:**
- User is a fast pattern-recogniser — absorbed all 10 lessons in one sitting
- Preference confirmed: full methodology overview before hands-on exercises
- Alpaca/financial domain context held throughout all lessons

**What each lesson established:**
- Lesson 7 (IDD): CDK stacks are IaC spec documents — every resource comment cites the ADR that motivated it. `cdk diff` before every production deploy.
- Lesson 8 (Testing): Tests are derived from specs. Schemathesis auto-generates contract tests from the OpenAPI spec. 3-layer pyramid: unit (moto) → contract (schemathesis) → integration (real services on merge to main).
- Lesson 9 (Runbook): Phase 3 "Document Reality". Four financial-app incident playbooks written. Never update audit_events; add RDS Proxy to prevent Aurora connection exhaustion.
- Lesson 10 (Capstone): Price Alerts feature as end-to-end IDD walkthrough. IDD cheat sheet produced. 8-question final quiz covering all 10 lessons.

**Next step for the user:** Write a real spec package for one Alpaca feature and bring it to production. The methodology sticks in the building.
