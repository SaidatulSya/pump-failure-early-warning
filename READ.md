# Pump Failure Early Warning

## Problem
A water pump has repeated breakdowns issue. Planner wants early alert so intervention can happen before the pump fails, but with less false alarm.

## User and decision
**User**: planner

**Decision**: Planner wants to switch to the backup pump and schedule an inspection before the duty pump fails

## Warning horizon
- The planner needs at least 4 hours to arrange for backup pump 
- How long does it take from last good value to before the pump breakdown: to be confirmed in EDA

## What counts as a failure
A failure is the first row where **machine_status changes to BROKEN**. The BROKEN and RECOVERING rows after it are 
downtime and are excluded from training.

## Success criteria
Catch at least 5 out of 7 failures, at least 4 hours ahead, with no more than 1 false alarm per week
Why 1 per week: with about 1 real failure every 3 weeks, more false alarms than that would lead the team to ignore the alerts (alarm fatigue).

## Baseline to beat
1. **Simple rule:** alert when one key sensor goes outside its normal range
   (sensor and range to be chosen in EDA).
2. **Slope rule (my original TTF approach):** alert when a sensor's rolling
   slope rises faster than a set limit (sensor, window and limit to be chosen in Week 2).

