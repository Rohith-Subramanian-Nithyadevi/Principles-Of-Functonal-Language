# Principles of Functional Languages

A small Haskell program that works with an SQLite database. It creates a `users` table if there isn't one, adds a row, then reads every row back and prints it.

## Run it

You need GHC 9.4 or newer and Cabal, both available through [GHCup](https://www.haskell.org/ghcup/).

```bash
cabal update
cabal run
```

The output is one line per user, for example `(1,"Rohith")`. Each run adds another row. Delete `test.db` to start again.

On Windows, clone into a short path such as `C:\code`. If `cabal run` reports `createProcess: does not exist`, the path to the program is too long.

## How it works

Everything is in `app/Main.hs`, using the [`sqlite-simple`](https://hackage.haskell.org/package/sqlite-simple) library:

- `execute_` runs a statement with no parameters, here creating the table.
- `execute` fills in `?` placeholders safely, here inserting the name.
- `query_` reads rows into Haskell values; the type `[(Int, String)]` tells it how to convert each column.

Licensed under Apache 2.0.
