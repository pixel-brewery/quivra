# Database footprint and query cost

Read for data models, ORM generation, queries, authentication paths, indexes, background jobs, growing tables and any build or process that runs short of memory. Combine [backend](backend.md), [platform](platform.md) and [testing](testing.md). Examples name Prisma and PostgreSQL; other stacks keep the same principles through their own tools.

## Measure before deciding

- Name the symptom, then measure it before and after with the same command. Report numbers with their conditions; a guess is not a finding.
- Separate compile-time memory, process memory, query count and query duration. They have different causes and fixes.
- A higher memory limit, a longer timeout or more workers hides growth. Use one only as a documented exception after the cause is known, and remove it when the cause is fixed.
- Compare real responses before and after a data-access change. Ignore only values that also differ between two unchanged runs.

Useful evidence: compiler diagnostics and traces for types, a heap profile after garbage collection for processes, recorded statements per request for queries, and execution plans for access paths.

## Generated clients and types

- Generate exactly one client per schema and process. A second client doubles types, loaded code and memory, and makes the same model two incompatible types.
- Construct the client once. Two injection tokens for the same service share one instance.
- ORM types can repeat a model's field list for every relation. Central models such as tenant and user then dominate every compiler run. Measure the generated size, and give it a limit that fails the build.
- Transform generated types only when equality is proven line by line, leave unknown shapes untouched, and never edit the runtime client.

## Queries per request

- Count statements per request. Every sequential statement costs a network round trip, and a small connection pool makes other requests wait.
- The authentication path runs for every request. Load subject, rights and access state once, with only the required columns. Do not repeat a check that the same request already made.
- Never query inside a loop over records. Load facts that apply to the whole list once, and load facts per record with one batched query.
- Check permissions with a lean projection, not with the complete user record. Share a resolved right only within one evaluation; a later decision reads it again.
- Select only needed fields. Prefer joined relation loading when it was measured and its results were compared.
- Give every list a unique tie-breaker such as the identifier. Equal sort values have no guaranteed order.
- Keep transactions short. Do not open one for a single read, and never wait for a provider inside it.

## Indexes and plans

- Index foreign keys used by joins, deletions or storage references, and the status and due columns that background jobs poll. Columns that only name an author usually need no index.
- Remove an index when a longer index or a unique constraint has the same leading columns. Verify predicate, sort direction and operator class first.
- Small development data hides missing indexes because full scans are cheap there. Inspect plans with sequential scans discouraged; a remaining scan on a growing table needs an explanation.
- Contains-search needs a suitable text index or a bounded candidate set.

## Growing tables

- Decide retention when a table is created, not when it is full. Name the period, the owner and what stays.
- Delete in small batches, skip locked rows, limit the work per run and report the count. Automatic deletion is a product decision and needs the owner's approval.
- Logs of frequent jobs grow fastest. Estimate rows per day before shipping them.

## Completion

Report what was measured, the before and after values, the remaining hotspots and what was not measured. Add the cheapest guard that would have caught the problem: a size limit, a single-client check, or a test that fails when a loop starts querying.
