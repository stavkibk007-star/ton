TON Bug Bounty Review Rules

Flag only security-relevant issues with realistic normal-operation impact.

Prioritize:
- consensus validation mismatch;
- validator/collator invariant mismatch;
- TVM gas/crash/global_version bugs;
- signature/auth/domain separation issues;
- fund loss/freeze in standard contracts;
- unauthorized state transition;
- stake/reward/accounting bugs.

Reject:
- local file/env/operator input;
- shell injection in local scripts;
- code style;
- theoretical issue without attacker path;
- misbehaving validator only causing useless work;
- known/public/fixed issue;
- no PoC/no state transition.

Every finding must include:
1. exact file/function/line;
2. attacker-controlled input;
3. normal reachability;
4. expected invariant;
5. actual violation;
6. concrete impact;
7. PoC or exact local test needed.
