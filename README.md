# base-docs-xpath

What a query is in the base family: XPath over an mrepo, stopping at a shortcut, the hops across mrepos through haicc.

A URI that selects is a query: standard XPath's forward part (XPath
2.0), built in phases. Within one mrepo a query walks its tree, nodes and the documents
beside them, and stops where a shortcut leads to another mrepo. Going on
from there is a hop, `haicc`'s: the rest of the query is sent to the
mrepo the shortcut leads to. How a URI is written: the URI
documentation.

## Links

- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## A query

Phase 1, built:

| | | example |
|---|---|---|
| step | a child by name, any child, the node itself | `swarms/swarm-1`, `swarms/*`, `.` |
| filter | a leaf compared: `=`, `!=`, `<`, `<=`, `>`, `>=` | `*[name='sam']`, `*[size>2]` |
| filter | a leaf is there; a leaf by a path | `*[name]`, `*[value/uri='main/host']` |
| filter | `and`, `or`, `not()`, brackets; several in a row | `*[size>2 and name='sam'][state]` |
| filter | a position, alone in its filter, from 1; the last | `*[2]`, `tags[last()]` |
| filter | a position compared: `position()`, `last()`, `+` and `-` between numbers | `*[position()<=50]`, `*[position()>last()-50]` |
| function | `name()`, `starts-with()`, `contains()` | `*[starts-with(name,'s')]`, `*[name()<'1795482773435']` |
| value | a quoted text, a number; `@leaf` is `leaf` | `'sam'`, `3` |

Refused, and said as such: descendants (`//`), the union (`|`), a bare
number joined with something else, the axes written out (`::`), a filter
inside a filter, the other functions. The parent
(`..`) is not built: a query looks forward only.

## Its meaning

- **It parses, processes and continues**: a segment, the steps up to a
  filter or the end, is walked; a filter makes the set smaller; and so
  on.
- **A file's document continues the tree below it**: a step that names
  no child is looked for among the document's keys. With crud brought
  over (the human, 2026-12-02: "retire .node.json with this step"; "wait with query into data ( that is boundary crossing ) unless you really need it now"; "start with simple create, read and delete of data change records"; built with crud): `.node.json` retired, a folder has no
  document; a node's data its topic's data change records; a query into that data (a step or a
  filter reading a record's value from its position) waits, a boundary
  crossed, not in that step. A list is a child
  that repeats: its key names every item, in order, a position picks
  one.
- **A document's key in its URI form**: `publicKey` as `public-key`.
- **Comparing**, as XPath 2.0: with a number on a side, as numbers; two
  texts as text, an order (`<`, `>`) too: names of one length that are
  digits order as their numbers do. A filter that compares several
  values holds when one of them does.
- **A position** is the place of a node among those the step selected
  under the same parent, in the order they came: alone in its filter
  (`[2]`, `[last()]`), or compared (`[position()>last()-50]`: the last
  50). A filter of positions and names alone reads no document: a range
  of a folder costs its listing.

## Standard only

- **XPath 2.0's forward part**, in phases; nothing that looks back or
  up. 2.0, not 1.0 (the human, 2026-11-24: "why not sticking with xpath
  2?"): it is typed, as data with a schema is; it works on ordered
  sequences, as a topic's records are; it orders text as text. What was
  built to 1.0 is 2.0 too. A form outside the standard is not built:
  `starts-with()` and `contains()` say what a wildcard in a value
  would.
- **A leaf in a filter** is a child holding a value: a document's key
  with a value under it. `@name` is accepted and means the same as
  `name`.
- **A name in a filter is a URI's**: lowercase, by the URI's rules; a
  document's key in its URI form, `[owner/public-key='k1']`.

## The result

- **A logical query hands back an `XPathRequest`** (what was first
  called its `XPathResult`: "Single access point"): it says what was
  asked and how that is translated to its storage (its metadata: the
  logical query, the storage's structure, the moment it is fixed at,
  how far it is read, the physical query it is at).
- **It is read through an `XPathIterator`**: the next node is asked
  for, each at its logical address: the standard's iterator form.
- **More is fetched behind the scenes**: when the reading crosses the
  end of what the request holds, it gets its next slice itself,
  through a reference it holds privately (the human, 2026-11-24: "the
  XPathResult contains a reference to programmatically request more").
  No reader sees a slice, and none asks for one.
- **XPath's logic is internal**: getting more is a call inside the
  program that holds the result, never a request record (the human,
  2026-11-24: "XPath logic is internal, not through data request
  records").
- **How many a reader takes is the reader's own**: a page that shows a
  hundred takes a hundred and stops; that has nothing to do with the
  data layer's slices, and only the slices it took are fetched.
- **Simple, and extended in one place**: how more is fetched is given
  when the result is made (today a physical query on the stored tree,
  by the storage's structure type). Another way of storing, or of
  reaching what is stored, is another such reference; readers do not
  change.
- **One way to query**: an mrepo's `query` hands back the result, and
  nothing else does: there is no second form answering everything at
  once. Who wants all of it reads the result to its end; the choice is
  the reader's, not built into how it asks (`mycelium-xpath`;
  `mrepo-base-xpath`, `query`).

## The node set

- **A query answers a node set**: a data structure, logical: what was
  asked, where it has read to, and what its storage is. It travels as
  it is.
- **No data until it is read**: its data is loaded a batch at a time;
  its size the topic's type's (50), or the request's `batch` flag
  (`--flags batch=<n>`, a global flag as `log` is: the human,
  2026-12-01, "batch flag on request ? (these are global flags)"), for
  tuning and for testing a reading across slices with a few records.
- **Each batch by a physical query**: the query's text for the tree as
  it is stored, generated from the node set by its storage's structure
  type (`mycelium-xpath-physical`), executed by the same engine. The
  node set is where logical becomes physical, and each physical query
  is in the request's log (`batch`: the logical query, from where, the
  physical query, how many came).
- **A structure type a way of storing**: `tree`, a plain tree read as
  it is: its physical query is the logical one, its answer one batch;
  `offset-files`, a topic's records, each a file named by its offset in
  folders by its digits: batches of 50 from the latest back, each
  physical query inside one folder, by name and position, no record
  opened to choose them; `topic-folder`, a flat topic's records, each a
  file named by its offset in its folder itself. A topic's is its
  type's, said by its variant (below, "Structure at a medium
  transition"): no config says it.
- **Fixed at the time of the request**: a topic's node set is fixed by
  the topic's latest offset when it is made; what arrives after is not
  in it.
- **A command reads it to its end**: what a command answers is all of
  it; an action reading through `exec.xpath` takes what it wants.

## Both visible

- **The logical request** is the request: its record in `request/done`.
- **What the physical side did for it** is in the `xpath` layer's log
  (`xpath/log`): a record an `XPathRequest` made through `exec.xpath`,
  naming its request, each physical query its logical ones stood for,
  with what it gave and how long it took ("Single access point"). A
  layer of the XPath machinery's own, committed at checkpoints apart
  from any request (`base-docs-package`, the mrepo's `/xpath`).
- At `--flags log=verbose` the same queries are in the request's own
  log too (`batch`).

## Single access point

Decided (the human, 2026-11-30: "so it remains a caching
issue that should be resolved at the xpath level: Request the property
required as a URI, it is resolved by xpath and the value returned. Then
caching can be build at that level (with clear on write), as it is then
a single point. We will have to think the same way for handlers: as URI
resolved by xpath"). Built (2026-12-01): the `XPathRequest`, its
history and its log, `exec.xpath`, the reference loaded lazily; the
code switched over a reader at a time (below, "XPath everywhere,
logically"). Not built: the cache; handlers by URI.

- **Its implementation package the runtime** (the human, 2026-11-30:
  "xpath development is a runtime concern, isn't it?"; "but there is its
  'implementation package'. I think it is runtime, but what that
  actually means is that the active packages are runtime plus its
  dependencies"): XPath is implemented by `base-package-runtime` and
  runs in its ring. A package reaches it through the execution, a
  runtime function handed in with the action's context (`exec.xpath`,
  built), so every package of an mrepo that reads through it runs the
  runtime's XPath. Each package still carries its own copy, through its
  modules' closure (`mrepo-base-execute` imports it), and code that
  calls `query` itself runs that copy (none of the working set's
  actions since `goto` was switched over, 2026-12-02: through
  `exec.xpath`, logically): a package's actions run in its own bundle, on its own copies;
  across packages, a command (`exec.run`) or the runtime's functions
  (`exec`), never an import.
- **An `XPathRequest`, made from a query, fulfilled by its processing**
  (the human, 2026-12-01: "Can I propose a change for name:
  XPathRequest - the reason being that it should be created from a query
  and 'fulfilled' through processing (the same as for our inbox/outbox
  requests)"; "it matches that we create on object - from initial
  request upto final result extraction - that contains its full
  history. We can then use it to log locally, and on completion keep a
  log of it"): what was the `XPathResult`, renamed; the iterator the
  standard's. Internal: never a request record, never in a plane
  ("The result"). It holds its whole history (its record in the log adds
  the request that made it, its mrepo, its offset, its number, and its
  command, as the execution keeps it): the logical
  query, how it is read (`mode`, the storage's structure `type`,
  ascending or not); the offset it is fixed at (none for a plain tree);
  each physical query, the first the one that fixes it (`fixes`), with
  where it read from (said as text: its shape is the structure's), its
  text, how many it gave, how long it took (none where nothing
  measures); how many were read; how it ended (`read` to its end, or
  `left`). While it lives, the local log is written from it: each
  physical query's history entry gives the request's `batch` entry; completed, it is kept, a record of XPath's own type in the
  `xpath` layer's log (`xpath/log`, "Both visible"), naming the request
  that made it: one record an `XPathRequest` (the human, 2026-12-01:
  "one record per XPathRequest, agreed"), its type
  `haiccing/base-package-runtime/xpath-request`, the record the composed
  `.../xpath-request/record` ("xpathRequest.record as subtype?"; a
  stream's record, `.../xpath-request/stream/record`, as its topic is
  stored); always
  written to start, a config to guard it later (the human: "start with
  always written? we can guard it with a config later"). Since the
  readers switched over (2026-12-01) every action-side read is one: some
  nine records at an mrepo's start (its boot hook's activations, its
  commission's transitions, the info extract), three a registry load,
  growing with each restart; nothing cleared yet (housekeeping, and the
  config, later).
- **One call, a set** (the human, 2026-12-01: "why not
  exec.resultset(uri) returning an array, a single item is just a
  special case"; "yes", to the set read as needed): `exec.xpath(uri)`
  hands back the URI's `XPathRequest`, fulfilled with its set: `all()` the array,
  `take(n)` the first n, `take(1)` the single item (a topic's latest
  record, read from the latest back), `iterateNext()` one at a time;
  nothing read beyond what is taken.
- **A set of references, loaded lazily** (the human, 2026-12-01: "for
  files it is filename and not file contents. Accessing would load the
  contents. We do lazy loading, so create structures that accommodate
  this"): each item a reference, its logical address and its kind; a
  leaf's value carried in it; a file's contents not loaded until they
  are accessed, through the reference (`content()`, loaded once; the
  file's storage handle not handed out); a node's and a folder's as
  today.
- **Its shape, the result's as built**: `exec.xpath(uri)`, awaited (its
  topic fixed as it is made), the URI as a form holds it (its layer
  first, `request/done/*`), read logically unless the action says as
  stored (`exec.xpath(uri, { mode: 'physical' })`, a request's
  `physical` flag passed on: `crud/read`'s); on it `iterateNext()`,
  `take(n)`, `all()`, `stopped()`, `metadata()`, `layer`, as the
  result has them, `history()` and `complete()` (the execution completes
  each as its request ends). Made for each execution context, so
  a command run inside (`exec.run`) logs under its own action. Only
  those made through `exec.xpath` are kept; its reads of the `xpath`
  layers are not ("Both visible").
- **Large result sets** (the human, 2026-12-01: "pencil in large
  results set where the result set structure retrieves slices
  internally 'when needed'"): the result fetches its slices itself as
  the reading crosses them, each a physical query ("The result", "The
  node set"); built for a topic's records (`offset-files`,
  `topic-folder`) and a plain tree (one slice).
- **XPath everywhere, logically** (the human, 2026-12-01: "The
  statement just says: use xpath everywhere, probable needs a better
  phrasing. By using logical xpath everywhere it is independent of
  physical storage. That is the main purpose of the statement as a
  rule"): code reads an mrepo's data through logical XPath (a URI
  resolved by `exec.xpath`), never through its physical paths, so that
  nothing depends on how a layer is stored; how it is stored is the
  physical side's alone. **Where it holds** (the human, 2026-12-01:
  "Internal code may or may not use xpath"; "ok, agree with the rule"):
  action code, what runs in an execution, reads through `exec.xpath`;
  the runtime's own code, with no execution (its start, its intake, its
  checkpoints; the boot program and what lays an mrepo, `lay`, `build`,
  `place`), reads the storage it knows, hardcoded, its records type
  checked at build time. `boot/deploy` and `boot/teardown` are actions:
  what they read of the deploying mrepo goes through `exec.xpath` (its
  manifest; what is at the position it targets, and its links' index,
  2026-12-02). XPath's own
  machinery, what its walk reads to know what a position is (the
  variants, the shortcuts, the links' index), it reads by itself: no
  `XPathRequest` of its own, none kept in the log. A reader called
  from both reads through `exec.xpath` where it is given an execution,
  hardcoded where it is given the runtime. Switched over a reader at a time (2026-12-01): the
  first, the service's state (`mrepo-base-service`, `stateOf`): its
  topic's latest record, `exec.xpath('runtime/service-state/*')`, the
  first taken; a position that is no topic refused, never read as a
  folder. Then every action's read of a topic's latest in its own
  mrepo (2026-12-01, `mrepo-base-request`'s `latestOf`, `readLatest`,
  `updateOf`): the hooks, the manifest, the active protocols, the
  registry's types held, the service state; a topic whose folder is not
  there yet a topic with no record (its variant laid). Then the links'
  case (2026-12-02): the links' index read by the boot actions through
  `exec.xpath` (`latestOf`, `relinked`), and the deploy's read of a
  child's position in `main` (`child.js`, one `exec.xpath`). Then crud
  (2026-12-02): `crud/create` and `crud/delete` find their topic by its
  records' request, its metadata (`<URI>/*`, made, not read);
  `crud/read` reads its request to its end. Not built: the `info`
  layer's pages, reads of another mrepo. **Writes by path**: what
  an action writes is addressed as stored (`exec.put`, "Logical and
  physical"); the cache's "cleared on write" will need that write
  point.
- **Structure at a medium transition, a handler a type** (the human,
  2026-12-01: "structure is expressed by avro, types map to handlers. In
  practice (eventually) processing is invoking the mapped handlers on
  the input data (here XPathRequest). The type of the schema then
  specifies the properties that belong to it. An optimal chunk is a
  continuous stretch within the same 'medium', e.g. filesystem. An mrepo
  link is a hop to a different folder location etc. And XPathRequest
  that crosses mrepo boundary requires a 'child' XPathRequest to be
  executed on that mrepo. We need structure expression at 'medium
  transition'. Once on the filesystem the mode of selection is known,
  once you know the folder is a topic the mode of selection is known";
  "one XPathRequest per transition that needs it, it would be part of
  the handler doing it. A flat topic would have a record subtype but no
  additional folder structure for the physical"; "Mapped handlers are
  disjoint in the way they process so you can create different types
  for different cases without fear of 'crosstalk'"): a URI is walked
  as continuous stretches, each within one medium; where it reaches a
  position whose variant names a type (its structure, in AVRO), the
  medium changes and that type's handler selects from there (a topic:
  its records, from the latest back; a link to another mrepo: another
  location). A handler that needs it makes an `XPathRequest` of its
  own for its stretch, a child of the one it serves (across mrepos,
  executed there). A flat topic (records named by their offset in its
  folder) is a record subtype at its position, nothing more of its
  storage said; another way of storing records, another type, its own
  handler. Today's handlers fixed in code, chosen by type; the mapping
  is `type-handlers`'. Built (2026-12-01), the first cases: a topic
  recognised by its variant alone; a flat topic (any record subtype,
  `topic-folder`); a bucketed one (a stream's record,
  `.../stream/record`, `offset-files`); no `.layer.json` says a
  structure. Internal code knows its own storage, hardcoded, its records
  type checked at build time: the runtime's own streams (its boxes,
  `request/done`, `xpath/log`) are kept and read so, no XPath, no
  variant read (the human, 2026-12-01: "this is internal code that should watch the folder, doesn't need xpath - hardcoded. Harcoded and type checked at build remains. Internal code may or may not use xpath"); their variants are for code that does not know
  them. Not
  built: the handler mapping
  (the storage chosen by type in code), a walk across several
  transitions, a child `XPathRequest`.
- **Start with simple cases** (the human, 2026-12-01: "Start with the
  implementation of some simple cases and learn from it, don't pre-empt
  whatever complexity may be around the corner"): a case at a time,
  built and learnt from; what is not met yet is not designed ahead.
- **Visible, not hidden** (the human, 2026-12-01: "You have to get rid
  of the hidden files on main and elsewhere, we have chosen for a
  'visible' layer based approach"): what a hidden file holds today (a
  node's document, `.node.json`, retired with crud; a layer's
  declaration, `.layer.json`)
  goes to visible, layer-based data:
  structure by the variants in the `avro` layer, links in the `links`
  layer, documents as records. A shortcut is structure data: it goes to
  the `avro` layer, `avro/shortcuts/main/<position>.json` beside the variant
  at the same position (the human, 2026-12-01: "just removing the .shortcut.json is probably wrong. It is structure data and needs transferring to the avro layer"; "yes, I am happy with that"). A case at a time, as the switch-over
  meets each: built, a layer's storage by its variant (its
  `.layer.json` says its mode and what it is for, no `structure`), and
  the shortcut (2026-12-02: no `.shortcuts.json` any more); the rest
  not built. A node's existence and kind are structure (the human, 2026-12-02: "yes, structure in avro; But not all nodes may need structure information";
  built 2026-12-02, `main`'s): a node that needs it has a variant at its
  position in the `avro` layer, naming its type (`{"kind":"swarm"}`
  became the variant `haiccing/base-package-swarm/swarm` there), its
  folder kept by an empty `.keep`; a node that needs none has no
  variant: a plain position. A reference carries its position's
  variant; a node is one with a variant. Its data, records (the human, 2026-12-02: "(a), decide now, build with crud"; "node.json may contain data beyond structure. A node is not only a structural feature when linked, it has also data properties beyond structure and pure mrepo. So in principal it is a split between data and structure (and even possibly a duplication between the two)";
  decided; its data built with crud): what `.node.json` held splits
  between structure (in the `avro` layer) and data, the two possibly
  overlapping; a node's data is a flat topic in its own folder in
  `main`, its records named by their offset, the latest its data (a
  tombstone none), added by `crud`. Not built: its child nodes folders
  beside its records (the walk reads a topic's position as its records
  only); a linked node's data of its own beside its structure.
- **Caching at that point**: XPath is the single point every read goes
  through, so the cache is built there, cleared on write.
- **Handlers the same way**: a handler is requested as a URI, resolved
  by XPath (`base-docs-avro`, "Every type and subtype unique by its
  name"; the handler mapping, decided, not built).
- **One architecture, internal and external** (the human, 2026-11-30:
  "so everything is going to be accessible through URI, and xpath used
  for selection and navigation, we are going to set up schema mapped
  handlers and all that will be for internal and external
  functionality. Then there is a subset of protocol actions that is
  exposed as external API and then it depends on the implementation of
  the handlers how finegrained the functionality steps are - what it
  exposes to the request plane or not"): everything addressed by URI,
  XPath selecting and navigating, handlers mapped by schema, for
  internal and external work alike; a subset of protocol actions the
  external API; how fine-grained the steps a handler exposes to the
  request plane, its implementation's choice.

## Logical and physical

A query is logical: it navigates the structure as it finds it, and
knows nothing of how it is stored. What a logical reading hides is the
storage: the folders, the files' names.

- **A topic is a node; its children are its records**, in the order
  they arrived, read from the latest back.
- **A record** has the record's top level: `topic`, `offset`,
  `timestamp`, `headers`, and `value`, its data. Its own fields are
  written as attributes, its data by path:

```
done/*                                  its records, from the latest back
done/*[@offset=1795400000002]           one record: its address
done/*[@offset>1795400000002]           what arrived after a pointer
done/*[@offset<1795400000002]           from there back
done/*[value/form/protocol='crud']     by its data
done/*[@offset=1795400000002]/value/returned/message    a field of one
```

- **The offset is an index**: its digits say the folder a record is in.
  One record by its offset is a scan of that one folder; a bound says
  where the reading starts or stops, and nothing outside is touched.
- **A query says where, never how many** (the human, 2026-11-24: "I
  wouldn't do the count in the xpath"): no position in a topic's query
  (`done/*[last()]`, `done/*[position()<=50]`: refused, said). Who reads
  the result takes as many as it wants; reading comes from the latest
  back, a slice at a time, under the hood.
- **A reading has a direction**: from the latest back when none is
  said, as a log is read; ascending, from the earliest on in the order
  the records arrived, as an inbox is read after its pointer. The
  direction is said by who makes the result, in the program, and is in
  the result's metadata; it is no part of the query's text.

- **A record's address** is `<topic>/*[@offset=<offset>]`: what an
  answer says, and what reads it back.
- **Logical is the reading when nothing is said** (the human,
  2026-11-24: "turn the default to logical"): a topic is read as its
  records. **XPath selects, nothing more** (the human, 2026-12-02: "3
  is not refused but empty - an xpath selector that selects nothing.";
  "xpath doesn't 'know' about structure, it selects. That is all.";
  "the selector on a folder resolves to a folder, but there is nothing
  to read, not record."): the topic's own position, `notes`, resolves
  to its folder (a topic is entered below it, `notes/*`), no record
  there to read; a logical query below it that names none of its
  records (a path of its storage, `done/17954/...`) selects nothing, an
  empty set, not refused.
  `--flags physical` reads the layer as it is stored
  (`done/17954/179540/1795400000002.json`,
  `done/*[last()]/*[last()]/*[position()>last()-50]`): for looking at
  the storage itself, in a test or a repair. The flag is the one way to
  switch, a command at a time: no setting turns an mrepo's reading
  (it would break what relies on logical addresses there, and not
  reach the runtime's own reads). A layer that is a plain tree reads
  the same either way.
- **What a command writes to is addressed as stored**: an action
  writes by the stored path (`exec.put`). `crud` names its topic
  logically and writes the record where the topic's storage puts it
  (`crud/create notes`: `main/notes/<offset>.json`).
- **Not in scope yet**: a result read from outside the mrepo that made
  it. XPath lives in the mrepo's context; going across repositories
  comes when mycelium is a data repository. **Commands in chunks**
  (the human, 2026-12-01: "Couldn't we run with the constraint that
  commands must use chunks (for the moment) and do the across link
  selection later? We will do commands like haicc
  work-bench/swarms/swarm-1/node-1 service/stop for instance, not yet
  crud/read work-bench/swarms/swarm-1/node-1/folder-1/test"; "we will
  tackle the cross-boundary case when we do multiple layers and
  such"): a link is crossed by a command hop (`haicc`, `goto`: the
  query stops at the shortcut, the command forwarded with the rest of
  its URI), each mrepo resolving its own chunk; a selection across
  links, a result set gathered across mrepos, a child `XPathRequest`:
  later, with the cross-boundary case.

## Attributes

An attribute is a leaf: a field holding one value, written `@name`. It
is never an object.

- **A leaf or a node, nothing else.** A field with one value is an
  attribute (`@offset`, `@timestamp`); a field with structure is a
  node, navigated by path (`value/...`, `headers/...`).
- **The schema says which, where there is one.** In AVRO a field of a
  primitive type (a string, a number, a boolean, a timestamp, an enum,
  or one of those that may be null) is an attribute; a record, a map,
  an array is a node; bytes that carry a value of another type (an
  attachment's content) are a leaf, their value read by that type. This is known
  before any data is read.
- **A record's own fields are attributes, its data is below `value`.**
  The record (`haiccing/base-package-runtime`, `types/record.avsc`)
  gives `@topic`, `@key`, `@offset`, `@timestamp`; and the nodes
  `headers` and `value`: `*[@offset>1795312345678]`,
  `*[@offset=1795312345678]/value/returned/message`.
- **JSON follows the same rule.** Without a schema a leaf is found from
  the value at hand: a key holding a value that is no object. JSON
  documents are brought in line with AVRO's schemas, so that what is an
  attribute is said the same way for both.
- **Built now**: in a filter `@name` means the same as `name`, and a
  leaf is a key with a value under it; the engine does not yet tell
  the two apart (`[@value]` holds where `value` is there, structure or
  not), and `@name` is not a step (`*/@offset` is refused).
- **To come, with AVRO**: the attribute taken from the schema; `@name`
  refused on a field that has structure; `@name` as a step, selecting
  the value; a query checked against the schema before it reads; an
  index is on an attribute, the offset the first.

## Commands over nodes

- **Every command is a map over the nodes its URI selects**: one node,
  none or many alike. `crud/read notes/*` reads each record selected.
- **The routing URI is a query too**: `haicc <query> <command>` executes
  the command at each position the query selects, and sends it on with
  what is left of the URI where it reaches a shortcut.
- **What a request answers is the action's own**: what it says, and its
  data attached, each attachment typed (`base-docs-avro`, "The
  cascade"); what a URI resolves to is always an array of nodes; a
  command run at several nodes answers with what each gave, listed.

## Shortcuts

- **A link is in `main` only, today** (`base-docs-hdlc`,
  `known-issues`): the walk checks for a link in `main` alone, left from
  the hidden `.shortcuts.json`, though the structure is keyed by
  position across every layer, the layer its first segment
  (`avro/variants/<layer>/<position>`). Structure registration for the
  other layers is to come (the human, 2026-12-02: "I don't want link to
  be just main"; "we need structure registration and such for other
  layers as well"; "You leave the rules as they are - known issues").
- **A shortcut** is a node in `main` whose data comes from another
  mrepo: registered as structure in the `avro` layer at its position,
  `avro/shortcuts/main/<position>.json`, `{ "mrepo": <its unique URI> }`
  (the runtime package's type `shortcut`), beside the variant there
  naming `link` (the human, 2026-12-01: "just removing the .shortcut.json is probably wrong. It is structure data and needs transferring to the avro layer"; "yes, I am happy with that"; built 2026-12-02). Written with
  its variant, in one commit, by the runtime's internal handler
  (`exec.runtime.link`, `base-docs-package`, `mrepo`, "The rules";
  the human, 2026-12-01: "Choose the option that best fits happy path execution"). Where it leads
  on this machine is the mrepo's own, in its links layer, the link
  mounted at the same position. One link a mount (the human, 2026-12-01: "Currently one link per mount, that will be extended to more when we implement data layers"); several
  sources at one node with the data layers.
- **A query stops at a shortcut**, with what is left of it: the rest, a
  query from that node as its root. A filter on the node it stops at
  goes with it. **A link is a mandatory chunk end** (the human,
  2026-12-01: "a link is a mandatory 'chunk end'"; built 2026-12-02):
  the walk ends its chunk at a position whose variant names `link`,
  whatever the reading (logical or as stored), as at any medium
  transition ("Structure at a medium transition"); the shortcut beside
  that variant says where it leads, `{ mrepo }`. Written together by one
  handler, the two do not disagree. The structure (the variants, the
  shortcuts) is read once an execution, by XPath itself; a link's link
  in the index once a query.
- **Every mrepo has a unique URI**, a path, `<namespace>/<name>`:
  `local/host`, a swarm's peer `swarm-1/peer-1`, a how-to's mrepo
  `haiccing/base-package-crud/howto/notes/boot`. A shortcut names the mrepo it leads to
  by it.

## Hops

- **Within one mrepo, XPath is internal**: every protocol uses it to read
  its own mrepo, nobody requests it.
- **Across mrepos, it is `haicc`'s**: `haicc/goto` takes a command to
  the position its URI names, executed there, or sent on at a shortcut
  with what is left of the URI. One hop is built. Alone, with no
  command, it returns the positions its URI selects, nothing read
  (`mrepo-base-haicc`, `goto`; built 2026-12-02); from the command
  line not yet (`haicc-base-app` asks for a command after a URI).
