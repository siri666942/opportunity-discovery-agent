# Verification Model

## 1. Purpose

Verification turns a pool of extracted job candidates into a smaller set of opportunities with evidence about the employer and the actual working conditions.

It begins with candidate reranking, then investigates the candidates with the highest combination of profile fit, information value, and unresolved uncertainty.

## 2. Candidate triage and reranking

The first Verification pass works on compact records rather than opening every source again.

Candidate priority should consider:

- fit with the job-seeker profile;
- whether accommodation and location are sufficiently specified;
- compensation information and working-hour clarity;
- listing freshness;
- whether the candidate represents a new employer, region, role, or industry;
- whether further research could resolve an important uncertainty.

The rerank stage is where a stronger model can compare ambiguous descriptions and employer names. Candidates that do not enter the verification batch do not need expensive identity resolution.

## 3. Entity resolution

The same organization may appear under a brand, branch name, recruiter name, dispatch agency, contractor, or legal company name.

Verification compares candidate names using source context and supporting attributes. Possible links are recorded with their evidence and rationale. When the relationship is not clear, the records remain separate.

The objective is to establish the roles of the parties involved:

- who published the listing;
- who conducts recruitment;
- who signs the agreement;
- who pays wages;
- who operates the worksite;
- which organization provides accommodation.

## 4. Claim-level investigation

Each opportunity is decomposed into claims that can be checked independently.

| Claim | Evidence to seek |
|---|---|
| Employer identity | legal entity name, registration details, official channels, contract entity |
| Vacancy | current recruitment notice, current recruiter response, current worksite |
| Role and duties | detailed job description, worker accounts, employer confirmation |
| Compensation | amount, pay basis, gross/net, deductions, settlement date |
| Working time | shift length, break, rest day, overtime |
| Accommodation | whether provided, address, cost, room occupancy, utilities, commute |
| Meals | included meals, shift coverage, deductions |
| Recruitment conditions | deposits, training charges, uniforms, medical checks, insurance |
| Contract | signing party, term, wage settlement, termination conditions |

A claim may be supported by one source and contradicted by another. Both observations remain attached to the claim.

## 5. Evidence model

Every evidence record points to:

- the claim it relates to;
- the source document;
- the relevant excerpt or page locator;
- publication and capture time where available;
- whether it is independent of other evidence;
- its stance: supports, contradicts, or contextualizes.

Reposted copies of one original source count as one evidence origin. A company registration record supports the existence and identity of an entity; it does not establish the quality of a specific job.

## 6. Verification output

A Verification report contains:

1. candidate and entity IDs;
2. rerank result and reason for investigation;
3. entity relationships and unresolved aliases;
4. claim-by-claim findings;
5. source IDs and supporting excerpts;
6. contradictions and confidence limits;
7. residuals that should guide the next search.

The report is concise. Detailed source material remains in SQLite and is retrieved by ID when needed.

## 7. Residual generation

A residual represents one actionable gap. It should include:

- subject type and ID;
- claim type;
- unresolved question;
- source IDs already checked;
- why the gap matters;
- suggested query or next investigation;
- priority.

Direction uses residuals to decide whether to create a targeted Discovery task, another Verification task, or a question for the job seeker to ask directly.
