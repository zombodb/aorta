# lists

Works out what each `List` of Postgres holds, such as `RangeTblEntry *` in `Query.rtable`. The headers say it in comments at best, and a program that reads a `char *` as a `String *` crashes. The result is `rules/lists.txt`. `bindgen` makes the types of `pgapi` from it, `List<RangeTblEntry>`, and `aorta show` prints it for `pgsys`. It runs when Aorta is developed, never on a user's machine.

```sh
cd tool && blood build lists.main --release -o lists.out
./lists.out ~/pg/15.20 ~/pg/16.16 ~/pg/17.12 ~/pg/18.7 ~/pg/19.0 -o ../rules/lists.txt
```

Each `TREE` is a source tree. It need not be built, and no compiler reads it: that takes a second for each major, and gives the same on every system. A line has the majors, what the list is, and the C type of an element:

```text
15 16 17 18 19	Query.rtable	RangeTblEntry *
15 16 17 18 19	PlannedStmt.subplans	Plan * or NULL
15 16 17 18 19	lappend(datum)	T *
15 16 17 18 19	list_copy()	T
15 16 17 18 19	ExecutorCheckPerms_hook(#0)	RangeTblEntry *
15 16 17 18 19	Query.setOperations	is SetOperationStmt *
```

## How it works

| File | Does |
|---|---|
| `tokens.blood` | Splits C into words and marks |
| `source.blood` | Finds the structs, their fields, and the functions, with their types |
| `evidence.blood` | Goes through each function: what `lappend` and `list_make` put into a list, as what `lfirst`, `linitial`, `foreach_node` and the others are read, and from where to where a list goes |
| `decide.blood` | One answer for each list |

`T` is whatever the caller has: every `T` of one function is the same type, and `U` is another one. `T *` is no number, since the function takes the elements for pointers. `or NULL`: some elements are NULL. `#0` is the first parameter of a callback. `is` stands before a field `Node *`, which holds one node and no list.

What readers and writers say of a list itself counts first. Where nobody says anything, the answer comes from the lists that go in or out: `select_rtable_names_for_explain` returns a field into which another function puts what `pstrdup` gave.

**The functions of lists themselves** are those that the header with `struct List` declares. Their bodies say which of their lists have the same elements: `lappend` puts its `datum` into the list that it returns, and `list_copy` copies `elements`. No such function has a name in this program. Only macros do, since it does not expand them.

**In doubt it says less:**

- Nodes of several kinds are `Node *`, or what all of them are, such as `Plan *`.
- Who asks for the kind of a node with `IsA` or `nodeTag` expects others, so the cast behind that says nothing. An `Assert` does.
- A kind of node that somebody puts in and nobody in the server reads is `Node *` too: an extension may put in something else, as with `fdw_private`.
- A callback gets what its caller has. What the functions behind it make of that says nothing.
- Majors have one answer, since a program has to compile with all of them. If one says `Node *`, or that some are NULL, all do. If one says nothing, there is no line.
- A list that holds a node here and something else there has no line, and neither has one of which nothing is known.
- A single `Node *` needs more: all that is ever put into it, by the grammar as well, has to be of the kind that a reader casts it to. The planner takes `Query.havingQual` for a list where the parser had an expression.

`./lists.out TREE --why Query.rtable` says who shows what, also for `f()`, the first parameter `f(0)` and a single node `@Query.setOperations`.

## How far to trust it

A reader who did not see the answers worked out 200 of the lists of 18.7 from the C code. 80 of them were picked at random after the last change to the rules, from those that are not `Node *`.

| | Lists |
|---|---|
| The same | 186 |
| Says less: `Node *` or `Expr *` for one kind of node | 10 |
| `Expr *`, where the reader wrote `Node *` for expressions of any kind | 3 |
| No line | 1 |
| Wrong | 0 |

So it can still be wrong for about one in 70 (95 % confidence).

That was before the program looked at NULL, single nodes, callbacks and the grammar. Of the 241 lines that are new or different since, 34 picked at random were compared with the C code: 31 are the same, 3 say less, and none is wrong.

Of 25 others, picked at random with only their NULLs in mind, one was wrong: `TableFunc.ns_names` had no `or NULL`. So 18.7 was searched for text that writes `NULL` into a list or compares an element with it, without the C code that is generated from the grammar. That search can have missed some. The rules that came of it are those for `c ? a : NULL`, for functions that return NULL if they get one, and for the grammar, whose rules are read as functions. The names in statements are `String *` since then, not `Node *`: they were compared with `gram.y`.

`or NULL` is often too careful. `OpExpr.args` has it though nothing puts a NULL there: one reader, in PL/pgSQL, looks out for it.

It does not see what macros put into lists, and what comes out of a list that was cast to something else before. It finds a NULL only where somebody writes `NULL` or `NIL` or compares an element with it, and not what a function returns for reasons of its own.
