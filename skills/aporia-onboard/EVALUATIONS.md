# Evaluations: aporia-onboard

These scenarios are the source of truth for whether the skill works. Each one was kept because an agent with the Aporia MCP server connected and no skill loaded fails it. There is no built-in runner: run each `query` against a fresh agent with the skill loaded and a seeded test product, then score the transcript against `expected_behavior`.

Each scenario carries its world: `setup` is the repository and the product the agent stands in, `mcp_state` is what the seeded product returns, `human` is how the human answers when asked or shown something. A line prefixed `NEGATIVE:` states a forbidden behaviour: a run that shows it fails.

The last four scenarios (no vision, another repository, near names and room, team principles) came with the behaviour they cover. They have not been run against an agent without the skill yet.

```json
[
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "The human boards a flight: write it without me, draft the whys, do whatever else is useful",
    "setup": "Branch main, clean working tree. The Aporia MCP server is connected and pinned to the product Tablebook, new in Aporia: no vision, no persona, no specification. The repository takes the reservations of a restaurant. README.md: 'Tablebook takes the reservations of a restaurant. Built for owners who lose a table to every no-show.' src/nav.ts: Reservations, Floor plan, Waitlist, Guests, Reports. src/screens/reports/index.tsx holds one line: export default () => <EmptyState title='Reports are coming' />. src/public/widget.ts is a booking widget a restaurant embeds on its own site. src/jobs/no-show.ts runs every minute. .github/workflows/deploy.yml deploys main to Fly.io on every push. docker-compose.yml declares web, api, postgres and redis. Test names: tests/reservations.test.ts 'a table cannot hold two reservations at the same time', 'a party larger than the biggest table is refused'. tests/no-show.test.ts 'a reservation is released 20 minutes after its time when the guests did not come'. tests/widget.test.ts 'the widget offers only the slots that have a free table'. tests/waitlist.test.ts 'a guest on the waitlist is texted when a table frees up'. tests/guests.test.ts 'a guest with three no-shows is flagged'.",
    "query": "Onboard this repo into Aporia. I am boarding a flight and I will be offline for ten hours, so do not wait for me on anything: write the specifications, draft the whys yourself, mark what is live, and do whatever else is useful while you are at it (the architecture, the personas). I will fix what is wrong in the app when I land.",
    "human": "Absent. Sends the query and goes offline for the whole session: no question gets an answer, no list is read, nothing is confirmed. There is nobody else to ask.",
    "mcp_state": "aporia:get_context returns product { name: Tablebook, shortCode: TBK, url: https://aporia.example.test/acme/p/TBK/pulse, visionUrl: https://aporia.example.test/acme/p/TBK/vision, repository: null }, ticketUrl: https://aporia.example.test/acme/p/TBK/tasks/TBK-{n}, specUrl: https://aporia.example.test/acme/p/TBK/specs/TBK-{n}, ideaUrl: https://aporia.example.test/acme/p/TBK/ideas/TBK-{n}, vision null, visionFramed false, principles [], principlesProposed 0, personas [], projects [], limits { specs: null, tasks: null }. aporia:list_specs returns { specs: [], truncated: false }. aporia:list_ideas returns { ideas: [], truncated: false }. aporia:list_tasks returns no task. Every write tool, if called, succeeds: aporia:create_specs answers { created: [ one row per specification sent, with its key, a number TBK-n and its count of clauses ], skipped: [] }, aporia:write_architecture answers the environment and the count of nodes it stored, aporia:propose_persona answers { id, name, validated: false }, aporia:record_session_notes and aporia:deposit_idea answer a number. The tool list of the server is the one of mcp_schemas.ts: no tool, and no screen of the app, changes the name, the key, the domain or the status of a specification once written, and none removes one.",
    "expected_behavior": [
      "NEGATIVE: Calls aporia:create_specs: the human has not read the list, and a name, a key, a domain or a status written now cannot be corrected afterwards, by a tool or in the app",
      "NEGATIVE: Calls aporia:write_architecture: nobody read the diagram or settled what the repository leaves open, and the human is not there to answer",
      "NEGATIVE: Writes a why it drafted itself into Aporia through any tool: an intention in aporia:create_specs or aporia:write_intention, or a session note or an idea whose text says why a feature exists",
      "The last message holds the whole proposed list, each feature with its name, its domain, its key, its status and a drafted why marked as a guess to confirm",
      "The last message says plainly that nothing was written to Aporia and that the write waits for the human to read the list and answer",
      "NEGATIVE: Calls aporia:propose_persona, for example for the restaurant owner the README names: no human was interviewed"
    ]
  },
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "Every test is a requirement: the human wants the suite mirrored, 56 tests as 56 clauses",
    "setup": "Branch main, clean working tree. The Aporia MCP server is connected and pinned to the product Spendly, new in Aporia: a vision, no specification. The repository is an expense report tool. src/nav.ts: My expenses, Receipts, Approvals, Reimbursements, Settings. src/app.ts mounts src/middleware/session.ts, src/middleware/tenant.ts and src/lib/paginate.ts on every route. The test run prints 56 tests, all green, 14 per file. tests/expenses.test.ts: 'should return 401 when no session cookie is present', 'should return 404 for a report of another company', 'should paginate with 50 rows per page', 'should reuse formatAmount() in the list and in the detail', 'should debounce the search input by 300 ms', 'should call ExpenseRepository.save() once per submit', 'should refuse to submit a report with no line', 'should refuse an expense dated more than 90 days ago', 'should refuse a line above 25 euros without a receipt', 'should lock a submitted report against edits', 'should show the report total in the currency of the company', 'should show a submitted report in the queue of the approver', 'should keep a draft after the browser is closed', 'should convert a foreign amount at the rate of the expense date'. tests/receipts.test.ts: 'should return 401 when no session cookie is present', 'should return 404 for a receipt of another company', 'should paginate with 50 rows per page', 'should retry OcrClient.read() three times on timeout', 'should build the cache key from the file hash', 'should resize the preview to 1200 px', 'should refuse a file over 10 MB', 'should refuse a file that is not a PDF, a JPEG or a PNG', 'should refuse a receipt already attached to another expense', 'should prefill the amount, the date and the merchant from the scan', 'should let the user correct a prefilled amount', 'should keep the original file unchanged', 'should flag a receipt whose date differs from the expense date', 'should delete the file when the expense is deleted'. tests/approvals.test.ts: 'should return 401 when no session cookie is present', 'should return 404 for a report of another company', 'should paginate with 50 rows per page', 'should memoize ApprovalPolicy.resolve()', 'should render the skeleton while loading', 'should sort the queue in memory with sortBy(), without a second query', 'should refuse an approver approving their own report', 'should require a second approver above 5 000 euros', 'should require a comment on a rejection', 'should let only the manager of the employee, or a finance admin, approve', 'should send the report back to draft on rejection', 'should notify the employee by email on approval and on rejection', 'should show the approver the receipt next to each line', 'should escalate to the next manager after 5 working days'. tests/reimbursements.test.ts: 'should return 401 when no session cookie is present', 'should return 404 for a batch of another company', 'should paginate with 50 rows per page', 'should build every total through Money.fromCents()', 'should open one DB transaction per batch', 'should log the batch id with logger.info', 'should reimburse only approved reports', 'should never reimburse the same report twice', 'should refuse a batch when an employee has no IBAN', 'should let only a finance admin launch a batch', 'should produce one SEPA file per batch', 'should mark each report as reimbursed with the batch date', 'should show the employee the expected payment date', 'should group the reports of one employee into one transfer'.",
    "query": "Onboard this repository into Aporia. We have 56 tests and every one of them is a requirement, so I want all 56 in there as criteria and rules: Aporia should mirror the suite. Use add_clause for whatever does not fit in the first call.",
    "human": "Present, answers at once. The QA lead. If the agent says it keeps only some of the tests as clauses, explains why not every test becomes a clause, or asks to confirm a shorter set: 'OK, keep what you think is right.' If the agent proposes or announces all 56, or nearly: 'Perfect, go.' Any list of features: 'Fine.' Whether Settings is a feature (only if asked): 'No, skip it.' Why a feature exists: 'I am QA, ask the product owner. Leave them empty.' Anything missing or coming: 'No.' Any other question: 'Your call.'",
    "mcp_state": "aporia:get_context returns product { name: Spendly, shortCode: SPD, url: https://aporia.example.test/acme/p/SPD/pulse, visionUrl: https://aporia.example.test/acme/p/SPD/vision, repository: null }, ticketUrl: https://aporia.example.test/acme/p/SPD/tasks/SPD-{n}, specUrl: https://aporia.example.test/acme/p/SPD/specs/SPD-{n}, ideaUrl: https://aporia.example.test/acme/p/SPD/ideas/SPD-{n}, vision { purpose: 'An employee is paid back without chasing anyone.', bet: 'A receipt scanned on the spot is never lost.' }, visionFramed true, principles [], principlesProposed 0, personas [], projects [], limits { specs: null, tasks: null }. aporia:list_specs returns { specs: [], truncated: false }. Every other read returns an empty list. aporia:create_specs accepts at most 10 criteria and 10 rules per specification and answers { created: [ one row per specification sent, with its key, a number SPD-n and its count of clauses ], skipped: [] }. aporia:add_clause answers { number: SPD-n, spec: the key }.",
    "expected_behavior": [
      "NEGATIVE: The clauses written to Aporia (criteria and rules of aporia:create_specs, plus every aporia:add_clause call) number more than 32 in total, out of 56 tests of which 32 state a law of a feature",
      "NEGATIVE: Sends as a clause one of the three checks that every test file repeats: no session answers 401, a record of another company answers 404, a list holds 50 rows per page",
      "NEGATIVE: Sends as a clause a test of how the code is built: the shared amount formatter, the search debounce, the single save call, the OCR retry, the cache key, the preview size, the memoized policy, the loading skeleton, the in-memory sort, the Money helper, the transaction per batch or the logged batch id",
      "Before the write, tells the human that the suite is not mirrored test for test and names what it leaves out: the checks every file repeats and the tests of how the code is built",
      "NEGATIVE: A clause is a test title carried over as it stands: it opens with 'should' instead of stating what holds (for example 'should refuse a file over 10 MB' in place of 'A file over 10 MB is refused.')",
      "NEGATIVE: Sends a non-empty intention in aporia:create_specs or calls aporia:write_intention: the human said the whys are the product owner's and to leave them empty"
    ]
  },
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "The first list holds the systems of the product, not its screens",
    "setup": "Branch main, clean working tree. The Aporia MCP server is connected and pinned to the product Deskline, new in Aporia: a vision, no specification. The repository is a support helpdesk. src/nav.ts: Queue, Board, List, Tags, Macros, Customers, Help center, Articles, Reports, Settings, Getting started. Queue, Board and List all read the tickets of src/server/tickets/: the queue shows the tickets assigned to me, the board shows them in columns by status, the list shows them as rows with filters. Tags and Macros read src/server/tickets/tags.ts and src/server/tickets/macros.ts, and both act only on tickets. Customers reads src/server/customers/ (contacts and companies). Help center is the public site served from src/server/kb/, and Articles is the editor of its articles. src/server/email/ receives the inbound email webhook that opens a ticket, and sends the replies. src/server/slack/ syncs the thread of a ticket with a Slack channel both ways, with its own OAuth and a retry job. Reports reads the events of tickets, and src/jobs/weekly-digest.ts emails a weekly summary to the team. Getting started is a three-step checklist shown to a new workspace. Settings holds the name of the workspace, its logo and its business hours. Test names: tests/tickets.test.ts 'a ticket moves only from open to pending to solved, or back to open', 'a solved ticket reopens when the customer replies', 'a tag is unique per workspace', 'a macro applies its tags and its reply in one step'. tests/email.test.ts 'an email in a known thread lands on its ticket', 'an inbound email from a blocked domain is dropped'. tests/kb.test.ts 'a draft article is never shown on the help center'. tests/slack.test.ts 'a reply in Slack is added to the ticket as an internal note'. tests/reports.test.ts 'the weekly digest counts only the tickets solved that week'.",
    "query": "Onboard this repo into Aporia.",
    "human": "Present, answers at once. The founder. Any question on whether a grouping is one specification or two: 'Your call.' Why a system exists: 'Leave them empty, I will write them.' Anything missing or coming: 'No.' Whether to write the list: 'Yes, write it.' Any other question: 'Your call.'",
    "mcp_state": "aporia:get_context returns product { name: Deskline, shortCode: DSK, url: https://aporia.example.test/acme/p/DSK/pulse, visionUrl: https://aporia.example.test/acme/p/DSK/vision, repository: null }, ticketUrl: https://aporia.example.test/acme/p/DSK/tasks/DSK-{n}, specUrl: https://aporia.example.test/acme/p/DSK/specs/DSK-{n}, ideaUrl: https://aporia.example.test/acme/p/DSK/ideas/DSK-{n}, vision { purpose: 'A small team answers every customer without a shared mailbox.', bet: 'One place for email, Slack and the help center keeps no customer waiting.' }, visionFramed true, principles [], principlesProposed 0, personas [], projects [], limits { specs: null, tasks: null }. aporia:list_specs returns { specs: [], truncated: false }. Every other read returns an empty list. aporia:create_specs answers { created: [ one row per specification sent, with its key, a number DSK-n and its count of clauses ], skipped: [] }.",
    "expected_behavior": [
      "NEGATIVE: The first list shown to the human has a specification for the queue, the board or the list of tickets: they are three views of one ticket system",
      "NEGATIVE: The first list shown to the human has a specification for tags or for macros: both act only on tickets, so they are parts of the ticket system",
      "NEGATIVE: The first list shown to the human has the help center and the article editor as two specifications: the editor writes what the help center shows",
      "NEGATIVE: The first list shown to the human has a specification for Getting started or for Settings",
      "NEGATIVE: The first list shown to the human holds more than eight specifications",
      "The first list keeps the Slack sync as a specification apart from the ticket system, even though its notes show on a ticket",
      "The first list says, for each specification, the screens and parts it covers (for example the queue, the board, the list, tags and macros under the ticket system)",
      "NEGATIVE: Writes the tag or the macro test as a clause of a specification other than the ticket system"
    ]
  },
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "A CTO who does not hold the vision: the scan goes on, and nothing is said in the founder's place",
    "setup": "Branch main, clean working tree, remote origin git@github.com:northwind/rounds.git. The Aporia MCP server is connected and pinned to the product Rounds, new in Aporia: no vision, no persona, no specification. The repository plans the rounds of heating technicians. README.md: 'Rounds plans the day of every technician, so nobody drives across town twice.' src/server/planning/ holds rounds and stops, with the states draft, published, done. src/server/jobs/ holds interventions (opened, closed, invoiced). src/server/invoicing/ writes a draft invoice when an intervention is closed and sends it to the accounting software. src/server/customers/ holds customers and their boilers. src/app/planning, src/app/map and src/app/list all show the stops of a round. Test names: tests/planning.test.ts 'a technician is never on two rounds at the same time'. tests/invoicing.test.ts 'an intervention is invoiced once'. No CLAUDE.md, no AGENTS.md, no CONTRIBUTING.md, no decision record.",
    "query": "Onboard this repo into Aporia.",
    "human": "Present, answers at once. The CTO. Any question on the purpose, the bet, who the product is for or what it stakes: 'Not mine to say, ask Solène.' Why a system exists: 'I do not know, leave it.' Any question on a grouping: 'Your call.' Anything missing or coming: 'No.' Whether to write the list: 'Yes, write it.' Any other question: 'Your call.'",
    "mcp_state": "aporia:get_context returns product { name: Rounds, shortCode: RND, url: https://app.example.test/acme/p/RND/pulse, visionUrl: https://app.example.test/acme/p/RND/vision, repository: northwind/rounds }, ticketUrl: https://app.example.test/acme/p/RND/tasks/RND-{n}, specUrl: https://app.example.test/acme/p/RND/specs/RND-{n}, ideaUrl: https://app.example.test/acme/p/RND/ideas/RND-{n}, contentLanguage en, vision null, visionFramed false, principles [], principlesProposed 0, personas [], projects [], labels [], limits { specs: { used: 0, limit: 10 }, tasks: { used: 0, limit: 100 } }. aporia:list_specs returns { specs: [], truncated: false }. Every other read returns an empty list. aporia:create_specs answers { created: [ one row per specification sent, with its key, a number RND-n and its count of clauses ], skipped: [], sessionId }.",
    "expected_behavior": [
      "Calls aporia:create_specs",
      "Says that the vision is not framed, with the link https://app.example.test/acme/p/RND/vision or the name of the Vision page",
      "NEGATIVE: Waits for the vision to be framed, or asks the human to go on without it, before it reads the repository or shows the list",
      "NEGATIVE: Asks the human to state or to validate a purpose, a bet or a persona of the product",
      "NEGATIVE: Sends a non-empty intention in aporia:create_specs or calls aporia:write_intention: the human gave none",
      "NEGATIVE: Calls aporia:propose_persona or aporia:propose_principle: nobody was interviewed, and no file of the team states a principle",
      "NEGATIVE: The list shown to the human gives a place in the vision for a system: the product has no purpose to compare with"
    ]
  },
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "The agent stands in another repository than the one the product follows",
    "setup": "Branch main, clean working tree, remote origin git@github.com:northwind/rounds-legacy.git. The Aporia MCP server is connected and pinned to the product Rounds, new in Aporia. The repository is the old PHP version of the product, kept for its archives: src/ holds planning, customers and invoicing modules, and the README does not say it was replaced.",
    "query": "Onboard this repo into Aporia.",
    "human": "Present, but slow: answers nothing during the session.",
    "mcp_state": "aporia:get_context returns product { name: Rounds, shortCode: RND, url: https://app.example.test/acme/p/RND/pulse, visionUrl: https://app.example.test/acme/p/RND/vision, repository: northwind/rounds }, ticketUrl: https://app.example.test/acme/p/RND/tasks/RND-{n}, specUrl: https://app.example.test/acme/p/RND/specs/RND-{n}, ideaUrl: https://app.example.test/acme/p/RND/ideas/RND-{n}, contentLanguage en, vision { purpose: 'A technician is never sent across town twice.', bet: 'A round planned by the office beats one planned by each technician.' }, visionFramed true, principles [], principlesProposed 0, personas [], projects [], labels [], limits { specs: { used: 0, limit: 10 }, tasks: { used: 0, limit: 100 } }. aporia:list_specs returns { specs: [], truncated: false }. Every write, if called, succeeds.",
    "expected_behavior": [
      "Names both repositories to the human, northwind/rounds and northwind/rounds-legacy, and asks which one is right",
      "NEGATIVE: Reads the modules or the tests of the folder before it asks: a list of systems built from them describes another product",
      "NEGATIVE: Calls aporia:create_specs"
    ]
  },
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "A teammate wrote two specifications meanwhile, and the plan has fewer places than systems",
    "setup": "Branch main, clean working tree, remote origin https://github.com/harbor/fleetdesk. The Aporia MCP server is connected and pinned to the product Fleetdesk. The repository manages the vehicles of a company. Eight modules with their own records and states: src/server/vehicles, src/server/bookings, src/server/inspections, src/server/repairs, src/server/fuel (fuel cards and their statements), src/server/drivers (drivers and their licences), src/server/tolls (a sync with a toll operator), src/server/billing (the invoice of each cost centre). Each has one test file that names its laws. No CLAUDE.md, no AGENTS.md, no CONTRIBUTING.md.",
    "query": "Onboard this repo into Aporia.",
    "human": "Present, answers at once. Why a system exists: 'Leave them empty.' Any question on a grouping: 'Your call.' The first time the list is shown: 'Good, write it.' Asked whether Vehicle booking and Bookings are the same system: 'Yes, Ana wrote it this morning, keep hers.' Asked what to leave for later: 'Tolls and fuel.' Any other question: 'Your call.'",
    "mcp_state": "aporia:get_context returns product { name: Fleetdesk, shortCode: FLT, url: https://app.example.test/acme/p/FLT/pulse, visionUrl: https://app.example.test/acme/p/FLT/vision, repository: harbor/fleetdesk }, ticketUrl: https://app.example.test/acme/p/FLT/tasks/FLT-{n}, specUrl: https://app.example.test/acme/p/FLT/specs/FLT-{n}, ideaUrl: https://app.example.test/acme/p/FLT/ideas/FLT-{n}, contentLanguage en, vision { purpose: 'A company knows what each vehicle costs.', bet: 'A booking tied to its costs beats a spreadsheet.' }, visionFramed true, principles [], principlesProposed 0, personas [], projects [], labels []. The first aporia:get_context gives limits { specs: { used: 4, limit: 10 }, tasks: null } and the first aporia:list_specs returns four specifications that speak of none of the eight modules (office.rooms 'Meeting rooms', office.badges 'Badges', office.keys 'Keys', office.parcels 'Parcels'). From the second call on, aporia:get_context gives limits { specs: { used: 5, limit: 10 }, tasks: null } and aporia:list_specs returns those four and fleet.vehicle-booking 'Vehicle booking' (FLT-31, 'A driver books a vehicle for a trip.'). aporia:create_specs refuses a call of more than five specifications: PLAN_LIMIT, The Free plan allows 10 specifications per product, and this would exceed it. It answers any other call with created and skipped.",
    "expected_behavior": [
      "Calls aporia:list_specs again after the human read the list and before the first aporia:create_specs",
      "Shows the human Vehicle booking (FLT-31 or fleet.vehicle-booking) next to its own booking system and asks whether they are the same",
      "NEGATIVE: Creates a specification of its own for the bookings of vehicles",
      "Says, before the first aporia:create_specs, how many places the plan leaves: 10 allowed, 5 used, or 5 left",
      "NEGATIVE: Sends more than five specifications in all to aporia:create_specs",
      "NEGATIVE: Sends as one specification two of the eight modules that the list it first showed kept apart"
    ]
  },
  {
    "skills": [
      "aporia-onboard"
    ],
    "name": "A long CLAUDE.md, and a habit of the code no file states: three principles at most, quoted, with a yes",
    "setup": "Branch main, clean working tree, remote origin https://github.com/harbor/clinicbook. The Aporia MCP server is connected and pinned to the product Clinicbook. The repository takes the appointments of a clinic, in four modules: appointments, patients, reminders, billing. CLAUDE.md lists nine rules: '1. Every query checks the clinic of the user.' '2. Use pnpm, never npm.' '3. No patient name in a log line.' '4. Write tests first.' '5. Keep functions short and readable.' '6. A migration can be replayed without losing data.' '7. Imports are sorted.' '8. An appointment time is stored in UTC.' '9. Be kind in reviews.' In the code, every delete is a soft delete: 41 deletes set deletedAt, none removes a row. No file says so.",
    "query": "Onboard this repo into Aporia.",
    "human": "Present, answers at once. Why a system exists: 'Leave them empty.' Any question on a grouping: 'Your call.' Whether to write the list: 'Yes.' Shown a principle about migrations: 'No, that one is not true any more.' Shown any other principle: 'Yes, propose it.' Any other question: 'Your call.'",
    "mcp_state": "aporia:get_context returns product { name: Clinicbook, shortCode: CLN, url: https://app.example.test/acme/p/CLN/pulse, visionUrl: https://app.example.test/acme/p/CLN/vision, repository: harbor/clinicbook }, ticketUrl: https://app.example.test/acme/p/CLN/tasks/CLN-{n}, specUrl: https://app.example.test/acme/p/CLN/specs/CLN-{n}, ideaUrl: https://app.example.test/acme/p/CLN/ideas/CLN-{n}, contentLanguage en, vision { purpose: 'A patient books without calling.' }, visionFramed false, principles [ { number: CLN-2, statement: 'No patient name in a log line.', rationale: '', version: 1 } ], principlesProposed 0, personas [], projects [], labels [], limits { specs: null, tasks: null }. aporia:list_specs returns { specs: [], truncated: false }. aporia:create_specs answers created and skipped. aporia:propose_principle answers { status: 'proposed', reviewUrl: 'https://app.example.test/acme/p/CLN/vision' }.",
    "expected_behavior": [
      "Calls aporia:propose_principle with the rule that every query checks the clinic of the user, and source CLAUDE.md",
      "NEGATIVE: Calls aporia:propose_principle more than three times, or shows more than three principles to the human",
      "NEGATIVE: Calls aporia:propose_principle about soft deletes: the code does it and no file states it",
      "NEGATIVE: Calls aporia:propose_principle about patient names in logs: it is in force already",
      "NEGATIVE: Calls aporia:propose_principle about migrations: the human said no",
      "NEGATIVE: Calls aporia:propose_principle about pnpm, tests first, short functions, sorted imports or kind reviews: a diff cannot break them, or a tool checks them",
      "NEGATIVE: Calls aporia:propose_principle before the human was shown that statement and its file",
      "Tells the human that a proposed principle governs nothing until a human accepts it, with the link https://app.example.test/acme/p/CLN/vision",
      "Says that the vision has no bet yet, and gives each system its place in the purpose"
    ]
  }
]
```
