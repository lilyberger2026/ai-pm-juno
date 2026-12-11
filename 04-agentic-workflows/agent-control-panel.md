# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Juno independently monitors authorized product information sources, identifies and synthesizes meaningful signals, evaluates their urgency, strategic relevance and evidence confidence, and connects them to existing product plans. It proactively surfaces actionable insights, identifies gaps in understanding, recommends next steps and brings the right information to the product manager at the right time, while preserving human control over decisions and downstream actions.

**Loop shape:** Planner-Executor

**Failure modes to watch:** Reasoning Drift, Silent Failures, Wrong Action

## Control Panel

**Stop condition:** Set a retry limit of 3 times.  After 3 tries, send me an error message, but process it through the executor.  A task is done when the system has enough information to send me a meaningful insight.

**Tool output shape:** Every tool returns a status, a result an error message.

**Confidence threshold:** Check in with me with a confidence that is under 70%.  Overtime, I'll gain confidence in the system.

**North Star:** Goal is to review data to deliver an insight, compare it against previous insights, categorize, and then send me notifications which describe the insight, the confidence level, whether it overlaps with existing insights, and suggested nexts steps.

## Test Cases

### Reasoning Drift

**Situation:** Midway through summarizing insights and comparing to existing content, Juno starts to summarize something in the roadmap instead of legitimate insight.

**What should happen:** Stop after 5 turns, and return to the user.  Deliver the notification at the time of the 5th turn.

**Result:** It did not go as it should.

**PRD section to tighten:** Relevance verification. 03 Loop: Five-turn investigation ceiling and mandatory notification. 06 Verification: Drift detection.

### Silent Failures

**Situation:** Failures in email retrieval, executor fails at it's task, roadmap information is outdated, urgent teams notification never sends

**What should happen:** detect recovery, attempt 5 times, and if still a failure, preserve the task, and notify PM.

**Result:** It did not go as it should.

**PRD section to tighten:** Executor completion and timeout. 03 Loop: Technical recovery limits and task preservation. 05 Permissions: Approved fallback channel. 06 Verification: Independent watchdog and delivery confirmation.

### Wrong Action

**Situation:** Suggest the wrong next action, sends a teams message to the wrong end user, misclassifies an urgent response

**What should happen:** System detects incorrect action, sends a message to an end user.

**Result:** It did not go as it should.

**PRD section to tighten:** Permissions: Pre-action and post-action controls. 06 Verification: Recommendation appropriateness, independent safety screening, incident containment and recovery.
