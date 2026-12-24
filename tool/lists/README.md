# lists

Works out what each `List` of Postgres holds, such as `RangeTblEntry *` in `Query.rtable`. The headers say it in comments at best, and a program that reads a `char *` as a `String *` crashes. The result is `rules/lists.txt`, which `aorta show` prints. It runs when Aorta is developed, never on a user's machine.

```sh
cd tool && blood build lists.main --release -o lists.out
./lists.out ~/pg/15.20 ~/pg/16.16 ~/pg/17.12 ~/pg/18.7 ~/pg/19.0 -o ../rules/lists.txt
```

Each `TREE` is a source tree. It need not be built, and no compiler reads it: that takes a second for each major, and gives the same on every system. A line has the majors, what the list is, and the C type of an element:

```text
15 16 17 18 19	Query.rtable	RangeTblEntry *
15 16 17 18 19	select_rtable_names_for_explain()	char *
15 16 17 18 19	ExecTypeFromTL(targetList)	Node *
```

## How it works

| File | Does |
|---|---|
| `tokens.blood` | Splits C into words and marks |
| `source.blood` | Finds the structs, their fields, and the functions, with their types |
| `evidence.blood` | Goes through each function: what `lappend` and `list_make` put into a list, as what `lfirst`, `linitial`, `foreach_node` and the others are read, and from where to where a list goes |
| `decide.blood` | One answer for each list |

What readers and writers say of a list itself counts first. Where nobody says anything, the answer comes from the lists that go in or out: `select_rtable_names_for_explain` returns a field into which another function puts what `pstrdup` gave.

**In doubt it says less:**

- Nodes of several kinds are `Node *`, or what all of them are, such as `Plan *`.
- A kind of node that somebody puts in and nobody reads is `Node *` too: an extension may put in something else, as with `fdw_private`.
- If one major says `Node *`, all do.
- A list that holds a node here and something else there has no line, and neither has one of which nothing is known.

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

It does not see the grammar (`gram.y`), macros, and what comes out of a list that was cast to something else before. It does not say whether an element can be NULL.
