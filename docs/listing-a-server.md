# Listing a dedicated server

ADMG Exchange lists dedicated game servers alongside mods and modpacks. A game-server listing is a public GitHub
repository whose `.admg/exchange.json` lists your servers. You never upload server binaries, packages or keys to
Exchange: Exchange reads your repository through a read-only GitHub App, and the repository's GitHub wiki can be shown
as your listing's **Wiki** tab in the launcher.

## What you need

- A **public GitHub repository** for your listing, with its wiki enabled if you want a **Wiki** tab.
- A world key generated on each server machine. **Keys stay on the server**; only their SHA-256 fingerprints go in the
  repository.
- Agreement to the current
  [Terms of Service](https://raw.githubusercontent.com/ADMG-101/ADMG-101/master/docs/compliance/Privacy/Terms_of_Service.md),
  including the **Running a dedicated server** rules.

## List your server

1. **Create a public GitHub repository** for your listing (with its wiki enabled if you want a **Wiki** tab). If you
   want guided steps, open **Exchange**, then **Creator Hub**, then **Submit Project**, then **Game server** in the
   launcher—it shows the steps, checks your repository, and shows the dedicated-server Terms to agree to.
2. **Generate a world key on each server machine:**

   ```sh
   ADMG101.GameServer --new-world-key --server-id <id> [--keys FILE]
   ```

   This writes the private key to `world-<id>.key` beside the keys file—or in the current folder without `--keys`—without
   overwriting an existing file, and prints the JSON line (with `id` and `keySha256`) to add to your listing file.
   Never commit or share `world-<id>.key`.
3. **Add `.admg/exchange.json`** to your repository:

   ```json
   {
     "schema": 1,
     "project": {
       "id": "tidepool-games.littleroot",
       "type": "server-listing",
       "title": "Littleroot",
       "summary": "A friendly Emerald Expansion world cluster with seasonal team battles.",
       "categories": ["multiplayer"],
       "docs": {
         "wiki": true
       }
     },
     "listing": {
       "region": "US Central",
       "game": "emerald-expansion",
       "terms": "2026-12-13",
       "servers": [
         {
           "id": "emerald-1",
           "name": "Littleroot 1",
           "keySha256": "1111111111111111111111111111111111111111111111111111111111111111"
         },
         {
           "id": "emerald-2",
           "keySha256": "2222222222222222222222222222222222222222222222222222222222222222"
         }
       ]
     }
   }
   ```

   The fields a listing uses:
   - `schema`: Must be `1`.
   - `project.id`: `<your-github-name>.<project-name>` in lowercase, at most 48 characters, bound to your repository.
   - `project.type`: Must be `"server-listing"`.
   - `project.title`: Display title for your listing, at most 32 characters.
   - `project.summary`: Short summary shown in Exchange, 1 to 200 characters.
   - `project.categories`: 1 to 4 categories from the Exchange's fixed list (for example `["multiplayer"]`), not `tags`.
   - `project.docs.wiki`: Optional boolean; set to `true` to show your repository's GitHub wiki as the **Wiki** tab.
   - `listing.region`: Region where your servers are hosted—one of `US West`, `US Central`, `US East`, `South America`,
     `EU West`, `EU Central`, `Asia East`, `Asia Southeast`, or `Oceania`.
   - `listing.game`: Game id your servers run (for example `"emerald-expansion"`).
   - `listing.terms`: Terms of Service version you agree to. Must name the current Terms version (`2026-12-13` today),
     which the repository check names when it changes.
   - `listing.servers`: 1 to 32 entries, one per server:
     - `id`: Unique server id within the listing, 1 to 15 letters, digits, or dashes, matching `--server-id` when you
       generated the key.
     - `name`: Optional per-server display name, 1 to 32 characters.
     - `keySha256`: SHA-256 fingerprint printed by `--new-world-key`.

   A listing has no `release` section.

4. **Install the GitHub App** on the repository ([github-app.md](github-app.md)).
5. **Wait for discovery and review.** Exchange discovers the repository, checks `.admg/exchange.json`, and sends the
   listing to a moderator. Once approved, your listed servers appear in **Dedicated Servers** in the launcher whenever
   they are running.
6. **Start each listed server** with its id and its keys file:

   ```sh
   ADMG101.GameServer --server-id <id> --keys <FILE> ...
   ```

   The keys file holds these entries, with the key and the public key's files beside it:

   ```ini
   Ticket public key = ticket-public.pem
   Nakama = https://nakama.example.com:7350/
   Nakama client key = <Nakama's public client key, the one the launcher uses>
   Listing = tidepool-games.littleroot
   World key = world-emerald-1.key
   Address = play.example.com
   ```

   `Listing` is your `project.id`, and `--server-id` must be the id the key was made for, or Nakama won't sign the
   server in.

   The ADMG-101 launcher carries the real values in `social-server.json` beside it: `Nakama` is its `endpoint`,
   `Nakama client key` its `serverKey`, and `ticket-public.pem` holds its `ticketPublicKey`.

## What is reviewed again

After approval, any change to `.admg/exchange.json` (a new server, a new key, a new name or summary, region, anything)
goes back to a moderator. Until it's approved, the version approved before stays listed, so a server you add or a key
you replace can't sign players in yet. Players, mods and server settings aren't in the file and are never reviewed. Wiki
page edits aren't reviewed on each edit either, though a listing can be unlisted for them like for anything else that
breaks the Terms of Service.

## Terms of Service

Every listed server must be non-commercial and follow the **Running a dedicated server** rules in the
[Terms of Service](https://raw.githubusercontent.com/ADMG-101/ADMG-101/master/docs/compliance/Privacy/Terms_of_Service.md).
You cannot sell access, items, accounts, characters, or anything else from the server, and any donations toward server
costs must be pure gifts with nothing given in return that other players do not get. Read the Terms of Service for the
full rules.

A server that breaks these rules is unlisted from Exchange, and its listing can be refused again. If you disagree with
a decision, you can appeal ([appeals.md](appeals.md)).
