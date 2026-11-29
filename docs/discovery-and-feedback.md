# Discovery Strategy and Feedback Loop

## 1. Search space

The initial search space is intentionally broad. Do not lock the experiment to one city or one job category before seeing the evidence.

Candidate dimensions:

- **Platforms:** recruiting platforms (e.g. BOSS), social platforms (e.g. Xiaohongshu), employer career pages, local public employment services, official announcements, and other accessible public sources.
- **Geography:** nationwide; city and region are discovered and reprioritized from yield and constraints.
- **Industries:** hotels/resorts, ski resorts and winter tourism, scenic areas/theme parks, restaurants/catering, retail, logistics/warehousing, factories, event operations, and other sectors discovered during search.
- **Roles:** front desk, reception, service, cashier, guest guidance, ticketing, sales support, housekeeping, sorting, packing, and other low-entry roles.
- **Seasonal language:** 寒假工、短期工、雪季工、春节工、年前工、节假日工、临时工、员工宿舍、包吃住、包住、住宿补贴等。
- **Employer types:** direct employers, franchise branches, labor dispatch agencies, recruiting agencies, and service contractors. Keep these distinctions explicit.

The list is a starting vocabulary, not a closed taxonomy.

## 2. Query expansion

Search terms should evolve from observed evidence. For example:

1. A search finds a ski-resort job described as “雪季工”.
2. Discovery records that term and the associated role/location.
3. Direction may create new searches using “雪季工”, the resort name, “员工公寓”, and role-specific terms.
4. Verification may discover a separate contractor or a different employing entity, creating another search direction.

Query expansion should preserve provenance: record which source or observation suggested a new term.

## 3. Search task allocation

A task should define a bounded combination of:

- platform;
- query or query family;
- city/region scope;
- industry/role hypothesis;
- maximum items or time budget;
- exclusions and hard constraints;
- desired output fields.

Avoid creating a huge undifferentiated task such as “search all jobs in China”. Smaller tasks make worker output attributable and make marginal yield measurable.

## 4. Feedback metrics

Do not optimize for raw page count. Suggested metrics per task/query family:

- `results_seen`: search results observed;
- `documents_captured`: source records saved;
- `unique_documents`: after exact/near duplicate detection;
- `candidate_opportunities`: potentially relevant jobs;
- `constraint_match_count`: candidates apparently meeting hard constraints;
- `unique_employers`: distinct candidate employers;
- `verification_started` and `verification_completed`;
- `claim_corroboration_rate`: proportion of material claims with independent support;
- `contradiction_rate`: proportion of investigated material claims contradicted;
- `unknown_rate`: proportion still unresolved;
- `qualified_opportunities`: opportunities meeting hard constraints with sufficient evidence;
- `marginal_qualified_yield`: newly qualified opportunities per task, per 100 captured documents, or per unit time/cost;
- `tool_errors`, `blocked_attempts`, and elapsed time.

The exact denominator for “per hour” should be explicit: worker wall-clock time, total model time, or human time. Do not mix them.

## 5. Strategy update

At each iteration, Direction reviews the reports and chooses:

- **Expand:** a direction has promising qualified yield; add adjacent cities, employers, role names, and synonyms.
- **Deepen:** a direction has promising candidates but important claims remain unknown; create verification/follow-up tasks.
- **Reduce:** a direction repeatedly produces irrelevant, stale, unsafe, or low-yield results.
- **Explore:** test a new industry, platform, region, or vocabulary not yet represented.
- **Stop:** enough qualified candidates exist, marginal yield is low, or a hard safety issue makes the direction unsuitable.

A simple initial policy can be model-driven with explicit evidence and a bounded task budget. A numeric bandit or scoring algorithm is optional and should only be added if the first run provides enough observations to justify it.

## 6. Exploration vs exploitation

If the system only follows early high-yield results, it can lock onto a misleading niche. Reserve some search budget for unexplored directions. The fraction is not fixed yet; record the allocation per iteration and inspect whether exploration finds new qualified opportunities.

## 7. Residuals as feedback artifacts

A residual is not a dump of raw data. It is a concise document describing an unresolved question or evidence gap that can generate a new task.

Examples:

- “Recruiter claims free dormitory; no address or room conditions found.”
- “The same brand appears under two legal company names; identity link is unresolved.”
- “The job post says 180 RMB/day, but pay basis and deductions are not specified.”
- “An employee post mentions a deposit, but the employer identity is not confirmed.”
- “The source uses the term ‘雪季工’; this synonym has not yet been searched across platforms.”

Each residual should include subject/source IDs, question, why it matters, suggested query or verification action, and priority.

## 8. Stop conditions

Stop or pause a direction when:

- marginal qualified yield is consistently low;
- the platform is inaccessible or further access would violate its controls;
- the same listings are being repeatedly recirculated;
- the remaining unknowns require direct human contact;
- enough qualified options exist for the job seeker to compare;
- the candidate violates a hard constraint or a safety exclusion.

The overall experiment should stop searching when the shortlist is sufficient and human outreach becomes the bottleneck. More scraping is not always better.
