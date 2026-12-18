# Tennis Club Database

A MariaDB database for a tennis club (players, venues, courts, matches and sets) with a small Node.js and Express web front end.

## 📚 About

CS3101 (Databases), practical P2 (implementation), University of St Andrews, 2022. Solo project.

## 🎯 What it does

* Tables for players, player phone numbers, venues, courts, played matches and played sets, with foreign keys using `ON DELETE CASCADE`.
* Sample data loaded from the CSV files in `code/data/`.
* Three views: `view_grass_courts`, `view_win_count` and `view_contact_details` (which uses `GROUP_CONCAT` to merge a player's phone numbers).
* A `winner(match_id)` SQL function and a `proc_add_match` procedure that inserts a match and its sets, works out the winner and updates both players' Elo ratings.
* Web pages: a venue page listing who plays where and when, and a player page with a form to add players.

## 🧠 How it works

* `code/src/database/db.sql` creates the tables; `db-init.js` runs it and inserts the CSV data.
* `func.sql` holds the function and procedure; `views.sql` holds the views and depends on `winner()`, so it must be loaded second.
* `code/src/index.js` is an Express server exposing `/venues`, `/matches`, `/player` and `/player_phone` and serving the static pages in `code/src/static/`.
* The match-details query joins the player table twice (one alias per player) so names are shown instead of emails.

## 🏗️ Run it

It was written for the School of Computer Science MariaDB servers. Connection details live in `code/config.js`, which needs replacing with your own host, user, password and database. The steps below come from the report and the source; they were not run because the database is not reachable.

```bash
cd code
export PORT=<your port>      # the report uses the user id; npm start sets 21932 by default
npm i
npm run setup                # creates tables and loads the CSV data
mysql -h <hostname> -u <username> -p <database-name> < src/database/func.sql
mysql -h <hostname> -u <username> -p <database-name> < src/database/views.sql
npm start
```

The order matters: `views.sql` needs `func.sql`. Note that `package.json` lists no dependencies; the code imports `express`, `mysql` and `csv-parse`, so run `npm i express mysql csv-parse` if `npm i` does not provide them.

## 📁 Contents

* [Requirement.pdf](./Requirement.pdf): the assignment specification
* [report/report.pdf](./report/report.pdf): the report
* [dump.sql](./dump.sql): a dump of the database
* `code/`: Node.js server, SQL files, static pages and sample CSV data

The repository has no screenshots.
