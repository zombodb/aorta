# analyze

Reads the source of Postgres with clang and works out how each function must be used: who owns its result, what it borrows, what may be NULL, whether it raises errors, and what must be true before the call. It does the same for every hook and callback. The result is `rules/contracts.jsonl`, from which `bindgen` makes `pgapi`; see [`rules/SKILL.md`](../../rules/SKILL.md). It runs when Aorta is developed, never on a user's machine.

```sh
cd tool && blood build analyze.main --release -o analyze.out
./analyze.out ~/pg/{15.19,15.20,16.15,16.16,17.11,17.12,18.6,18.7,19rc1,19.0} --macros ../rules/macros.txt -o ../rules/contracts.jsonl
./analyze.out ~/pg/18.6 --why table_open --evidence table_open
```

Each `TREE` is a source tree in which `./configure --enable-cassert` and `make` have run, with the server installed in a directory of it (`TREE/*/bin/pg_config`). Give all majors at once: the file holds them all. What is said of one major comes from its own source alone. Only whether a number gets a type of its own is decided for all of them. `rules/contracts.jsonl` holds on macOS arm64 and Linux x86-64: run it on Linux first, on trees that were built there, and then on the Mac with `--also` and the file from Linux. Several minors of one major become one contract that is safe on all of them; give the older first ([a new minor](../../rules/SKILL.md#a-new-minor-of-postgres)). Each function about which two minors differ gets a line.

| Option | Does |
|---|---|
| `-o FILE` | Writes what is known about all trees |
| `--evidence FUNCTION` | Prints what is known and what each caller does with the result |
| `--why FUNCTION` | Prints how it can throw |
| `--reviewed FILE` | Compares the answers in `rules/reviewed.jsonl` with what is known. Without a TREE it takes what is known from `-o FILE` |
| `--check` | Holds each claim against every call in core and contrib: kind, grade, function, calls, broken calls and where, separated by tabs |
| `--also FILE` | Contracts that `-o` wrote on another system. What `-o` writes now holds there too, and each function about which the systems differ gets a line |
| `--clang PATH`, `-j N` | The clang to use, and how many compilations at once |

```text
table_open: error
  src/backend/access/table/table.c:44: table_open calls relation_open
  src/backend/access/common/relation.c:61: relation_open calls errfinish
  src/backend/utils/error/elog.c:539: errfinish calls pg_re_throw
  src/backend/utils/error/elog.c:2013: pg_re_throw calls siglongjmp
```

It exits with 1 if a file of the server could not be compiled or a file was left out for a reason it does not know, and names the file. The same trees and compiler always give the same bytes.

## What the claims are worth

| Grade | Means |
|---|---|
| `proved` | It follows from the source. |
| `shown` | Most callers do it. It can be wrong. |
| `strict` | Nothing is known, so this is the choice that can only refuse good code. |

`open` lists what a person still has to decide. `notes` lists questions that do not keep the function out of `pgapi`; they stand above it as `OPEN`. **A claim with nothing open is still not the whole contract**: a demand that few callers show is missed, and nothing says so. Section 4.3 of the rules document has the measurements.

`throws` is `"no"` only if no path leads to a jump, to an unknown function, or to a function pointer that can hold one of those, or if no such path can be taken: each function is walked backwards, and the conditions on the way are kept. `errstart` raises if its level is `ERROR`; what goes wrong in a report above that ends the process, and so does every error once `proc_exit_inprogress` is set.

`raises_if` says when it can raise: all conditions of one of these lists hold, such as `typmod >= 0`. A list can say too little, never too much. If it is missing and `throws` is not `"no"`, it can raise for reasons that no argument shows. Conditions never come from an assertion, because a server without assertions goes on there.

`null` of a parameter says whether it can be NULL. Each function is walked with NULL for that one argument, in `nulls.blood`: a way to where something is read through it, or to an assertion that it is not NULL, makes it `"never"`. If no way gets there, NULL does no harm. Then it is `"maybe"` if Postgres passes NULL somewhere or the code has a use for it, and `"never"` if it is only refused. What is stored is for its later readers to decide, in `stored.blood`. `null_trips_if` lists when the call must not get NULL though it is `"maybe"`: all conditions of one of the lists hold, such as `nkeys > 0`. A list can forbid too much, never too little.

What a call through a pointer reaches is known in three cases:

| The pointer | What it can be |
|---|---|
| is an argument | what each caller passes: `qsort` with a comparison that never raises does not raise |
| is in a table that is `const` | the functions in that table |
| is a member of an object in a variable, as in the hash tables | what the function that made the object puts there for these arguments, if nobody else stores into that member or that variable |

Its limits:

| Limit | Effect |
|---|---|
| Any other function pointer counts as able to raise | `pfree` is `"indirect"` |
| To write a `WARNING` can fail | a function that only warns is `"error"` |
| An error caught by `PG_TRY` still counts | the same |
| Tables in shared memory are not followed through `ShmemInitHash` | `BufTableLookup` is `"error"` |
| Code behind an option that this build lacks is not seen | analyze a build that has the ones that matter |

For a callback, `"not seen"` for a lock means that only the nearest callers were searched.

### Which numbers belong together

`tool/families` reads the text of the headers, of the server and of its callers, without clang, in a second for each version. Constants that go to the same parameter, compared or passed, are a family, with the rest of their block that has the same first words. A parameter is of a family if all that reaches it is, also through other functions, variables and members. The name is that of C's enum or type, else the first words of the constants. All versions settle on one name and one set of places.

A place stays an integer if

- somebody passes it a bare number other than 0 or a size, or reckons with it;
- it takes constants of two families, as the options of `heap_insert`;
- it takes an enum that begins at a number named elsewhere, as wait events do: others can have more of the same numbers;
- its function has the same C type in another major, and there it is an integer, of another family, or the enum does not exist;
- C has a type for it, and few places with that type show constants of one family, as `Oid` and `AttrNumber`.

A family is dropped if one in ten of the parameters that take it also takes something else: extensions could then have numbers of their own.

Constants are flags if somebody combines or tests them as bits and most have a single bit.

### What an assertion demands

`asserts` lists what must be true at the call so that no assertion fails, in the function or anywhere below it: `list->length > n`, or `HaveRegisteredOrActiveSnapshot()` only if `relation->rd_rel->reltoastrelid != 0`. It follows from the code, through branches, calls and what they write. `--check` lists each call in core whose arguments break one; there must be none.

| Limit | Effect |
|---|---|
| Something on the way has no name: a value from a loop, a private struct, a call through a pointer | The condition is left out, and `asserts_open` is true |
| Of a loop only the first turn is walked | A demand of a later turn is missed |
| Two addresses that start from different parameters count as different, unless they reach the same member | An alias between them is not seen |
| A write counts only if it surely happens or the function does it itself | A condition can be demanded although some callee may have made it true |

With `index`, the condition keeps an index inside its array: `forknum < 4`. That counts in every build, for nothing stops it. If the function tests the index itself, nothing is asked. With `maybe`, something without a name in C decides too.

| Limit | Effect |
|---|---|
| Only an array whose length the code says counts, and not one with a single element at the end of a struct | An index into `List.elements` has no limit here |
| Only an index that is given counts, or the one next to it, not one that is worked out from it | `values[n * 2]` asks for nothing |
| `asserts_open` is only about assertions | An index can be missing although it is not set |

### How far a call goes behind a pointer

`reads` and `writes` of a parameter say how many bytes from the pointer on are touched: `natts * 8`, or up to a zero. A size that the type of the pointer says already is left out. `measured` is true if that is all, in the function and everything below it. Without `measured`, it may go further, however much is listed. A size is never too small, but it can be too large: a condition that has no name in C is left out, and `maybe` says so.

| Limit | Effect |
|---|---|
| Only memory reached from the pointer itself counts, not what a pointer found there points at | `char **` is measured by its elements, not by the strings |
| The pointer is kept, or handed to a function pointer, to assembler or to a function without source | Not `measured` |
| The size is read from memory that may have changed since the call | Not `measured` |
| `bsearch` calls its comparison with one element at a time | What the comparison reads beyond that is not seen |
| A `Datum` can be a pointer | It has no size here |

### What a call does to locks

`locking` lists the server's lightweight locks that a call takes, gives back or leaves held, as far as C has a name for them: `ProcArrayLock`, `&entry_ref->shared_stats->lock`. Nothing about these locks is built in. A function that stores an address in a global list, with the mode beside it, and raises the counter of the list takes a lock, and one that lowers the counter gives one back. The rest follows from the calls.

| `does` | Means |
|---|---|
| `takes` | The caller must not hold it, or it waits for itself forever |
| `gives back` | The caller must hold it, and does not afterwards |
| `holds after` | The caller holds it afterwards. `answer` says after which answer, if not after all |

`only_if` are conditions that all hold then. With `maybe`, something without a name in C decides too. `locking_open` is true if there can be more, for example what only may happen further down.

| Limit | Effect |
|---|---|
| Spinlocks and heavyweight locks have no such list | They are not here |
| A lock that a loop picks from many has no name | It is not listed, and `locking_open` is true |
| Two locks without a common object may be one | Giving one back makes what is said of the other `maybe` |

### What a critical section forbids

`critical` says what an assertion of Postgres forbids in a critical section, in every call of the function: "always", or "unless allowed", if it asks an object for leave. Which member holds that leave comes from the assertions, and which function gives it from the code that writes the member. The one name built in is `CritSectionCount`.

| Limit | Effect |
|---|---|
| The function does it only on some ways | Nothing is said |
| Postgres itself calls the function in a critical section | It says `used`, and `forbidden` only if the function asserts it itself. `--check` prints a line `critical` for each of these |
| The object has no name in C | `asks` is empty, and `kind` has its type |

## How it works

| File | Does |
|---|---|
| `tree.blood` | Picks the files. The build's own lists of objects say what is in the server, and `make -n` says how each file is compiled. |
| `ir.blood` | Reads one line of LLVM IR: a call and its arguments, a string, a source position. |
| `body.blood` | Follows a pointer back through one function, and the tests it passed on the way. |
| `graph.blood` | Joins all files into one call graph and spreads each fact through it. |
| `flow.blood` | Follows one function's values: where a result comes from, what happens to a call's result on each path. |
| `contract.blood` | Spreads ownership, NULL, lifetime and state through the call graph, and counts what callers do. |
| `trace.blood`, `state.blood` | Follow a value through one function in order, and what state it is in at each call. |
| `doubts.blood` | What is left to say of a version once all of it was looked at: which NULLs are allowed because nothing speaks against them, which beginnings have an end, which kinds of functions a person should read although nothing is open, and `ends_nothing`, which takes that back for those that can free, close or give back nothing. |
| `anytime.blood` | Proves which functions need no transaction, from what the end of one puts back: nothing they can reach changes that, goes where it points, fails because of it, or gives back what was noted down as the transaction's, such as a lock. A library without source needs none: it can only call what somebody gave it, and whoever supplies a function answers for it. It runs after the contracts of the callbacks, which say what a function that nobody knows may need. What is not proved is `transaction`. |
| `critical.blood` | Says what stops a call in a critical section: it follows the assertions back through all ways of a function to its start, with the count of sections at one. |
| `current.blood` | Finds which memory context is current after each function: the one before, one with a name, or nobody knows. `CurrentMemoryContext` is a variable like any other here. Code behind a pointer is taken to leave it alone; `--evidence MemoryContextSwitchTo` lists the functions called that way that may not. |
| `nulls.blood` | Says what NULL in each argument leads to, and on what conditions. |
| `homes.blood` | Says in which memory context the new memory in a result is: it follows the context back from the call that makes the memory to where the function starts. Contexts are known there as `estate->es_query_cxt`, say. |
| `habits.blood` | Finds functions that switch a lock on and off, what must be locked or filled, and what runs without a transaction. |
| `terms.blood`, `steps.blood` | Say what each value is, as a formula over parameters and memory, in as many bits as C has there. |
| `demands.blood` | Walks each function backwards from its assertions to what must be true at the call, and through all callers. |
| `sizes.blood` | Walks each function backwards from what it touches in memory to how far that is behind a parameter. |
| `locks.blood` | Finds the list of held locks, and walks each function backwards from its end to what it does to them first and last. |
| `types.blood`, `said.blood` | Say such a condition in C, with the names of the headers. |
| `pairs.blood` | Finds functions that begin something and those that end it, from what each does to global memory and from what callers do between. |
| `check.blood` | Holds claims against every call in core, and withdraws guesses that it contradicts. |
| `linked.blood` | Finds which functions a call through a pointer can reach, through members, globals and arguments. |
| `callbacks.blood` | Works out the contract of each callback from its calls and its implementations. |
| `minors.blood` | Joins the minors of a major, and finds what an extension can link to in only one of them. |
| `api.blood` | Joins that with the C declarations and grades it. |
| `externals.blood` | What the C library and ICU can do. A function that is not listed counts as able to throw. |
| `explain.blood` | Prints how a function can throw. |
| `study.blood` | From trees to contracts: what `aorta` can call. |
| `main.blood` | The command line. |

## Tests

`blood test analyze`, in `tool/`, takes a few seconds. It includes the whole analyzer on [`corpus/`](corpus/), a small server in C whose contracts are known: `corpus/contracts.jsonl`. After a change that is meant to alter them, write them again and read the difference:

```sh
WRITE_CORPUS=$PWD/analyze/corpus/contracts.jsonl blood test analyze
```

Postgres's own source is read only on request, because each tree takes about 40 s. Name built trees as above:

```sh
PG_SOURCES="$HOME/pg/17.11 $HOME/pg/18.6" blood test 'analyze.real source has no hole, and gives known answers' --release --timeout 900
```

It fails if a file of the server was not read, or if a function that somebody has looked up in the source gets another answer. That the shipped contracts make types that accept correct code and refuse known mistakes is tested in [`tool/bindgen/tests`](../bindgen/tests/), which needs only installed servers.
