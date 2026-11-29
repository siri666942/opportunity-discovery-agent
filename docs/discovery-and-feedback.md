# Search Strategy and Feedback

## 1. Search space

Direction controls a search space formed by several dimensions:

- **Platform:** BOSS, Xiaohongshu, employer websites, public recruitment pages, local employment services, and other sources discovered during the run.
- **Geography:** Beijing, Tianjin, and surrounding cities are natural starting regions. More distant cities remain candidates when compensation or the overall package justifies relocation.
- **Industry:** hotels and resorts, winter tourism, ski resorts, scenic areas, catering, retail, logistics, warehousing, factories, events, and new sectors discovered during search.
- **Role:** front desk, reception, service, cashier, guest guidance, ticketing, sales support, housekeeping, sorting, packing, and other accessible roles.
- **Time and season:** winter-break work, short-term work, seasonal work, Spring Festival staffing, and other temporary hiring windows.
- **Vocabulary:** terms from the initial query set plus phrases discovered in listings and first-hand reports.

The dimensions are combined into bounded search tasks. A task should be specific enough that its yield can be measured and compared with other tasks.

## 2. Initial task generation

The first Direction iteration creates a coverage matrix across platforms, regions, industries, and role/query families.

For example:

- BOSS × Beijing/Tianjin × hotel/front desk × 寒假工/短期工;
- Xiaohongshu × ski-resort regions × seasonal service roles × 雪季工/包住;
- employer websites × resort operators × accommodation-related terms;
- public recruitment pages × surrounding cities × catering and retail roles.

The first matrix should create broad coverage. Later iterations should be driven by observed yield rather than expanding every combination equally.

## 3. Discovery task definition

Each task should include:

- platform;
- query or query family;
- city/region or industry scope;
- profile constraints;
- maximum number of pages/items;
- input/output token budget;
- browser-call or time budget;
- fields to extract;
- existing source IDs or hashes to skip.

A Discovery Worker processes the task and writes each source and opportunity record to SQLite as it goes. It returns IDs and aggregate counts, not a large concatenated text dump.

## 4. Yield measurement

Useful metrics include:

- search results observed;
- pages/posts captured;
- unique source documents;
- extracted opportunity candidates;
- profile-fit candidates;
- unique employer candidates;
- candidates selected for Verification;
- verified or corroborated candidates;
- new cities, industries, roles, and query terms discovered;
- elapsed time and approximate token/tool usage.

The key metric is not the number of pages. It is the number of new, relevant candidates that survive Verification, measured against the effort spent in that search direction.

## 5. Direction updates

After each batch of Discovery and Verification work, Direction chooses among five actions:

- **Expand:** allocate more tasks to a direction producing strong candidates.
- **Deepen:** investigate candidates whose job conditions or employer identity remain unresolved.
- **Reduce:** allocate less effort to directions producing repeated, stale, or irrelevant results.
- **Explore:** test a new region, industry, role, platform, or vocabulary family.
- **Redirect:** use a newly discovered employer, worksite, job term, or residual to open a different search branch.

The search vocabulary is learned from the data. A discovered term such as “雪季工” or “员工公寓” becomes a candidate query family; it is then tested across relevant platforms and regions.

## 6. Exploration and exploitation

Direction balances two forms of search:

- **Exploitation:** expand the directions that have already produced useful candidates.
- **Exploration:** reserve tasks for regions, industries, platforms, and terms that have not been tested enough.

The allocation can initially be model-decided and recorded in each strategy iteration. A numerical bandit or scoring policy can be introduced after enough task outcomes exist to make it useful.

## 7. Residual-driven search

Verification residuals become targeted follow-up tasks.

Examples:

- accommodation is advertised but the actual location is unknown;
- the legal employer differs from the recruiter name;
- salary is stated but the calculation basis is missing;
- one source reports a deduction that has not been corroborated;
- an employer name or role term discovered during verification has not been searched on other platforms.

A residual contains the subject ID, unresolved question, relevant source IDs, suggested query/action, and priority. Direction decides whether to send it to another Verification task or use it to create a new Discovery task.

## 8. Iteration record

Each Direction iteration records:

- metrics and reports reviewed;
- search directions expanded, reduced, or newly explored;
- tasks created and their budgets;
- residuals selected for follow-up;
- expected outcome of the next batch.

This makes the search process inspectable: we can see not only what was found, but why the next round searched somewhere else.
