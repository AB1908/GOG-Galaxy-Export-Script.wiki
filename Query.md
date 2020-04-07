GOG Galaxy 2.0 uses an SQLite DB to store game information. This is located at:

```
C:\ProgramData\GOG.com\Galaxy\storage\galaxy-2.0.db
```

If you want to browse that database, you'll have to install the corresponding SQLite binaries for your operating system and you can find its guide [here](https://sqlite.org/cli.html). To open the database, use the `.open` command:

```
sqlite3> .open "C:\\ProgramData\\GOG.com\\Galaxy\\storage\\galaxy-2.0.db" (remember to escape the backslashes)
```

To list the available tables, use the `.tables` command like this:

```
sqlite3> .tables
```

This will give you a list of available tables. Of these, two are our primary concern. They are
- `OwnedGames`: Contains a list of all games we have using `releaseKey` which is the only relevant column.
- `GamePieces`: Contains a list of **all** the data used by the launcher and **not just what you own**. This includes the rows `releaseKey`, `gamePieceTypeId` and `value`. (The other column is irrelevant.)

You can check the columns using `pragma table_info(table_name)`:

```
sqlite3> pragma table_info(GamePieces)
```

Here's an explanation of each column:

| Column Name | Data Type | Use |
| ----------- | --------- | --- |
| `releaseKey` | `STRING` | This uniquely represents which game you have and which platform you own it on. It is typically of the type `platformname_gameid`, for example `gog_123134`. You can even have multiple releases on the same platform. For example, during some giveaways, Humble Bundle gave away a key as well as a DRM-free build of the game. This counts as two separate `releaseKey`s. |
| `gamePieceTypeId` | `INT` | This value identifies the type of info the corresponding `releaseKey` entry holds. Here are the following fields that are relevant:<br> - `170`, `239`: Both numbers indicate that the corresponding entry for `value` is the game's info.<br> - `171`, `244`: Both numbers indicate that the corresponding entry for `value` is the game's title.
| `value` | `STRING` | This simply holds the relevant text in the form of a JSON string. For example, `"{"title":"Alan Wake"}"`. A special value of note is the one corresponding to `170` and `239` valued `gamePieceTypeId`s. They contain all the data about the game as noted in the readme in the form of a single string. For example: `{"criticsScore":83,"developers":["Remedy Entertainment"],"genres":["Adventure","Shooter"],"publishers":["Microsoft Game Studios","Nordic Games Publishing","E-Frontier","Remedy Entertainment","Namco Bandai Partners","Legacy Interactive"],"releaseDate":1329350400,"themes":["Action","Horror","Thriller"]}` |

We need to obtain all the `Value`s pertaining to our owned games from the `OwnedGames` table. We can accomplish this using a [`JOIN`](https://en.wikipedia.org/wiki/Join_\(SQL\)). Here's the corresponding query:

```
sqlite3> CREATE TEMP VIEW MasterList AS SELECT GamePieces.releaseKey, GamePieces.gamePieceTypeId, GamePieces.value FROM OwnedGames JOIN GamePieces ON OwnedGames.releaseKey = GamePieces.releaseKey;
```

We create a temporary [view](https://en.wikipedia.org/wiki/View_\(SQL\)) so that it doesn't persist in the database and use a `SELECT` clause such that we select only those games' values which are present in the `OwnedGames` database. This actually contains a lot of duplicates as many games with different release key may actually be the same title. We could select unique titles, but then naming variations would cause issues. For example: Batman: Arkham Knight vs Batman - Arkham Knight. A simpler method would be to select by info as these remain unique to the game regardless of its title. So our next query is:

```
sqlite3> CREATE TEMP VIEW UniqueMasterList AS SELECT DISTINCT(MasterList.value) AS info, MasterCopy.value AS title FROM MasterList, MasterList AS MasterCopy WHERE ((MasterList.gamePieceTypeId = 239) OR (MasterList.GamePieceTypeId = 170)) AND ((MasterCopy.gamePieceTypeId = 171) OR (MasterCopy.gamePieceTypeId = 244)) AND (MasterCopy.releaseKey = MasterList.releaseKey);
```

Here, one may ask why a self join is necessary. This is because we want to move away from using `gamePieceTypeId` and instead make the title and info part of a single entry or row. We take a unique "info"/"details" value and match it with the second copy of `MasterList`. From there, we select the corresponding `releaseKey` and then select the title's matching the selected `releaseKey` from the `MasterList` copy. Now all we need to do is add the `releaseKey` from each title and group them all together to display all the platforms under a single title. Again we use `info` as the unique attribute:

```
SELECT UniqueMasterList.title, GROUP_CONCAT(DISTINCT MasterList.releaseKey), UniqueMasterList.info FROM UniqueMasterList, MasterList WHERE UniqueMasterList.info = MasterList.value GROUP BY UniqueMasterList.info ORDER BY UniqueMasterList.title;
```

We perform another join operation, this time on `MasterList` to select all entries that match a particular title based on the `info` attribute and add them together by concatenating those strings. To group them under a title, we use [`GROUP BY`](https://en.wikipedia.org/wiki/Select_\(SQL\)) while the [`ORDER BY`](https://en.wikipedia.org/wiki/Select_\(SQL\)) clause simply sorts the results alphabetically.