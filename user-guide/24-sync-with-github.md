# Sync with GitHub

*Keeping your collections in your own GitHub repo as readable files, sharing them with a team through commits, resolving clashes, and moving off Beacon Cloud.*

**In this chapter**
- [What it is](#what-it-is)
- [Connecting a repo](#connecting-a-repo)
- [What goes to GitHub](#what-goes-to-github)
- [Secret values](#secret-values)
- [Pushing and pulling](#pushing-and-pulling)
- [Resolving a clash](#resolving-a-clash)
- [Branches](#branches)
- [Copy or move from Beacon Cloud](#copy-or-move-from-beacon-cloud)
- [Changing or disconnecting the repo](#changing-or-disconnecting-the-repo)
- [Things to know](#things-to-know)

## What it is

GitHub sync keeps your Beacon data in a repo you own, as plain JSON files, next to (not instead of) [Beacon Cloud](16-cloud-accounts.md). Beacon Cloud follows one person across their devices; GitHub sync also lets a team share collections and review changes the way they review code. Each can be on or off independently. Everything is optional, and Beacon works fully offline without it.

One connection covers the whole app: one repo, branch and folder hold all your workspaces, collections, environments, flows, globals and mock routes.

## Connecting a repo

Open [Settings → Sync](18-settings.md) and click **Connect GitHub…** on the GitHub card. The `Connect a GitHub repo` window walks through four steps:

1. **Sign in.** Click `Sign in with GitHub`. Beacon shows a one-time code and opens github.com in your browser; enter the code there. Beacon connects through a GitHub App that you install on only the repos you choose. If it isn't installed on the repo you want, Beacon links to the install page. If the Beacon GitHub App is private, only the GitHub account that owns it can install it; Beacon says so instead of linking, and the App's owner has to make it public on GitHub first.
2. **Pick a repo.** Search your repos (`Search your repos`); each shows Private or Public. If yours isn't listed, type it in `Or type owner/repo` and click `Use this repo`; Beacon checks it with GitHub. `Create a new private repo for my APIs` opens github.com/new, then you install the App on it. A public repo shows a warning first, and [secret values](#secret-values) can't be turned on for it.
3. **Branch and folder.** Pick a branch (the repo's default is preselected) and a `Folder in the repo` (default `beacon`). Everyone on your team connects the same repo and folder.
4. **First sync.** Beacon lists what it will add to the repo from this computer. If the folder already has Beacon data, your teammates' data comes in and yours is added alongside; nothing on this computer is deleted. Click `Connect & sync`. If some of your items clash with the team's, the window closes with `Some items clash — open the GitHub panel to resolve them`: the repo is connected, and you resolve them from the GitHub button.

The card then shows `owner/repo`, the branch and the folder.

> **Note:** If the maintainer's build of Beacon has no GitHub App configured yet, the card says so instead of offering to connect.

## What goes to GitHub

`What goes to GitHub` has one checkbox per type: Collections, Environments, Flows, Globals and Mock routes. Collections, Environments and Flows are on by default; Globals and Mock routes are off. Everything of a ticked type syncs — there is no per-collection exclude. Saved response examples and imported API specs are not synced and stay only on this computer.

`How it looks in the repo` previews the folder layout: `beacon.json`, `workspaces.json`, then `collections/<Collection>/collection.json`, `<Folder>/_folder.json` and one `<Request>.json` per request, plus `socketio/` and `grpc/` (saved Socket.IO connections and gRPC requests, one file each, filed under their collection and synced with the Collections type), `environments/`, `flows/`, `globals.json` and `mock-routes.json`. Files are pretty-printed with a stable key order, so diffs stay small. Renaming a request renames its file.

## Secret values

**Secrets are off by default.** With `Also sync secret values` off, a secret variable is written with its key and no value, and auth credentials (bearer tokens, basic passwords, API key values, OAuth secrets and tokens) are written empty, unless they are `{{variable}}` references. Your own secret values stay on this computer, encrypted in Beacon's secret vault, and a teammate's empty secret never overwrites yours.

Turning the switch on shows a warning: anyone who can read the repo sees the values, and git keeps them in its history even if you turn the switch off later. Choose `Sync secrets` to confirm, `Choose which ones…` to tick individual secrets (every secret variable and auth field is listed), or `Cancel`. **A public repo can't turn secrets on.** The switch is per computer.

**If the repo is made public later,** Beacon notices before it pushes (and when you change the switch): it pushes with secrets off, turns the switch off, and says `This repo is now public, so secret syncing was turned off.` Values pushed while it was private are still in git's history, so rotate them.

For the secrets the switch leaves out, the values on this computer are yours alone: when a teammate changes something else in the same environment or request, you get their change and keep your own secret values.

With secrets on, you can't push a blank over a secret value already in the repo. To remove a secret, delete the variable or set a placeholder value instead.

## Pushing and pulling

The toolbar's **Sync** chip counts what is waiting, for GitHub and Beacon Cloud together: `Sync · ↑N ↓M`, where `↑N` is items you changed and haven't pushed, and `↓M` is items your teammates changed that you haven't pulled. Click it and the **GitHub · owner/repo** row shows the branch, the same counts, and its state in plain words (`Up to date`, `Offline`, `Slowed down`, `Reconnect`, `Can't push`). When GitHub refuses because the Beacon App isn't installed on the repo, the row offers **Install Beacon on owner/repo**; **Copy details** copies GitHub's own error. Beacon checks GitHub when it starts and when you open the panel, and updates `↑N` as you save. In the collection tree, **M** marks a changed item, **A** an added one, **D** one you deleted (all not yet pushed), and **↓** an item changed on GitHub and not yet pulled. **Open changes** in that row opens the panel:

- **From your team** — one row per changed item, with the author, time and message of the newest commit that brought it. **Pull** brings them in. Items you also changed show as clashes. A teammate's delete is listed by name before you pull. After a pull, Beacon reloads your data, so open tabs and lists show what came in.
- **Your changes** — one row per changed item with a checkbox. Write a message in `Describe your change` (prefilled from the item names), then **Commit & push**. `Push to a new branch and open a pull request for review` pushes a `beacon/…` branch and opens a pull request instead; `Open the pull request` follows the link.
- If GitHub has moved on, **Commit & push** pulls first. If that raises a clash, the push waits until you resolve it.

**Big syncs show their progress.** While a push, pull or check runs, the GitHub row in the Sync popover, the changes panel and the settings card say where it is: `Reading GitHub`, `Downloading files 30 of 90`, `Uploading files 120 of 512`, `Creating the commit`, `Updating branch main`, `Opening the pull request`, `Finishing up`. A sync of 20 files or more also gets a progress bar, and the chip counts it (`Sync · Pushing 120/512`). The first sync after connecting shows the same in the connect dialog.

**Cancel** stops the sync. A push cancelled before Beacon updates the branch changes nothing on GitHub, and your changes stay waiting: `Push cancelled. Nothing was changed on GitHub.` A cancelled pull changes nothing on this computer. Once Beacon is updating the branch (or opening the pull request), the push is as good as done, so Cancel is greyed out and says it can no longer be cancelled. Cancelling the very first push into an empty repo can leave just the Beacon folder's `beacon.json` on GitHub, and the note says so. If the push had to pull your teammates' changes first, those stay pulled.

Beacon sends a big push as a few large requests rather than one per file, so even hundreds of changes stay well inside GitHub's limits. If GitHub still asks Beacon to slow down, the chip says `Slowed down` and Beacon tries again later.

`When to push` chooses `When I click Commit & push` (the default, best for teams) or `Automatically on every save` (best solo): a few seconds after the last save, your changes go up as one commit with a generated message. Beacon also checks for teammates' changes every 5 minutes, and **Check now** does it on demand.

In auto mode, data pulled from Beacon Cloud shows up as GitHub outgoing and goes up on your next real save.

Pulled collections arrive with their scripts untrusted, as with shared or imported collections. A pulled change to a script or a visualizer template untrusts that collection again until you trust it on this computer.

## Resolving a clash

When you and a teammate changed the same field of the same item differently, Beacon combines everything that doesn't clash (`Combined for you`) and asks about the rest. Fields that only one side changed are taken from that side, and lists such as headers and variables merge by key, so two people adding different headers is not a clash. Request bodies and scripts are compared as whole text.

The clash screen shows both versions side by side. Choose one side, or `Keep both`: theirs stays, and yours is saved as a copy named `<name> (mine)`.

- **Your choice applies to the whole item**, not field by field.
- Secret values are shown as `••••`. When only a secret differs, the row reads `Secret value differs (hidden)`.
- `Edit by hand instead…` opens your version in the normal editor. The clash **stays open** until you pick a side.
- Several clashes are shown one after another.

Until a clash is resolved, the item keeps your version and pushing waits.

## Branches

**Branch: name** in the GitHub row of the Sync chip opens the branch menu. Use it to move your Beacon data between branches of the repo, much like `git checkout`, to start a new branch, or to **Promote** one branch into another.

- **Switch.** Pick a branch and the synced types on this computer (the ones ticked under `What goes to GitHub`) are replaced by that branch's versions. Items the branch doesn't have disappear locally; they are still on the branch you left. Switching never carries changes from one branch to another.
- **Unsaved tabs come first.** If request tabs have edits you haven't saved, Beacon asks about them before switching or creating a branch: `Save them` (they then count as changes on the current branch), `Discard them` (the tabs go back to what was saved), or `Cancel`.
- **Unpushed changes come next.** If you have changes that aren't pushed, Beacon asks what to do: push them, `Push to a pull request first`, `Discard them`, or cancel. `Push to a pull request first` is offered when the branch is protected and whenever a push has failed. Once your changes are in a pull request the switch goes ahead, but only for those changes as you pushed them: anything you edit afterwards has to be pushed or discarded too. Open clashes always block a switch, so resolve them first. Discarding keeps any item whose file on GitHub is broken (on a branch deleted from GitHub, Beacon may not know which files were broken, so check what you are discarding).
- **New branch.** Name it and Beacon creates it on GitHub at your current branch's latest commit and switches to it. Nothing changes on this computer. If the name is taken, Beacon offers to switch to that branch instead.
- **Secret values stay with each branch.** This computer remembers your secret values per branch (encrypted, and only when the OS keychain is available). The first time you visit a branch, secret values come from the repo if your secrets policy syncs them, and are blank otherwise; they are never filled in from another branch. Beacon asks before switching only when this computer can't store secret values securely (no OS keychain), because the current branch's secret values would then be cleared.
- **Not with Beacon Cloud sync.** Switching and New branch are off while Beacon Cloud sync is on, because Beacon Cloud would copy the swap to your other computers. Turn Beacon Cloud sync off to use them. Promote still works.
- **A branch deleted on GitHub** can still be switched away from. If it has unpushed changes, `Discard them` puts your data back to the last sync with that branch, and the switch can go ahead.

**Promote.** Choose `Promote into`, pick the target branch, and Beacon compares the two (`Comparing branches…`), summarises it in plain words such as "3 new requests · 1 changed environment" (and any files it would change outside your Beacon folder), and opens a pull request when you give it a `Pull request title` and click `Open pull request`. If a pull request between them is already open, you get that one. Review and merge it on GitHub. Open clashes block Promote. So do unpushed changes, unless they are already in a pull request.

> **Tip:** Use branches for changes you want reviewed, not for the differences between environments. If only URLs or credentials differ (staging versus production), keep one branch and use [environments](07-variables-and-environments.md) instead; a branch per environment makes you merge every change twice.

## Copy or move from Beacon Cloud

If you already use Beacon Cloud, the Beacon Cloud card has `Copy or move to GitHub…` (connect GitHub first, or it starts the connect flow). `Bring your Beacon Cloud data to GitHub` offers:

- **Copy** — put everything in GitHub too; Beacon Cloud keeps syncing your devices.
- **Move** — send everything, then turn Beacon Cloud sync off.

Pick what to bring and whether to `Include secret values` (off by default, same warning as above). Progress runs through: fetch the latest from Beacon Cloud, write files, commit and push, verify every file arrived, then (Move only) turn Beacon Cloud sync off. If a step fails, nothing is deleted. **If a move fails at the last step, Beacon Cloud sync may already be off** — check Settings → Beacon Cloud before assuming otherwise.

After a finished move, `Delete Beacon Cloud copy…` becomes available; type `delete` in the box to confirm. It **can't be undone**, turns off your public share links, and removes other computers' newer cloud-only edits from the cloud (their local copies stay). Saved examples and API specs are not in GitHub and stay only on this computer. Your GitHub copy and local data are not touched.

## Changing or disconnecting the repo

`Reconnect GitHub` (shown when your access was revoked or expired) only asks you to sign in again, then carries on from where you left off: same repo, same options, nothing picked again. `Change repo` runs the connect flow; it keeps your types, push mode and poll setting. Pointing it at the same repo, branch and folder carries on from the last sync and keeps the secrets setting too. A different repo, branch or folder starts with secrets off. `Disconnect` stops syncing; it never deletes anything in the repo or on this computer.

## Things to know

- You can also publish a collection's API docs into the same repo, outside the sync folder, as a separate commit. See [Publishing API docs](11-collections.md#publishing-api-docs).
- A hand-edited file that no longer parses is skipped with a visible error naming the file; the rest syncs. Files in the folder that aren't Beacon's are left alone.
- If the branch was force-pushed or deleted, Beacon treats it like a first sync: it compares by ID and asks about every difference. It never deletes your local data automatically.
- Offline or rate-limited, local work is unaffected and Beacon retries later.
- A folder written by a newer version of Beacon is not synced: Beacon says `This folder was written by a newer Beacon. Update Beacon to sync it.`
- **Only connect repos whose writers you trust.** Anyone who can push to the branch can change a request's or environment's URL. Your locally kept auth and credential headers go with the request to wherever its URL now points (only credentials typed into a URL itself are kept to their original host). Review teammates' changes the way you review code.
## Secret warnings before upload

Beacon checks outgoing files, paths and commit messages for common credentials, including private keys, tokens and embedded passwords. The warning shows categories and hides the matching values. It also applies to pull requests and API docs published through Beacon.

An automatic push stops on a match. Review **Open changes**, replace credentials with local variable references and try again. A manual push lets you choose **Push anyway** if you intend to share the flagged content. Anyone with repository access may be able to read it in Git history. Pattern matching can miss credentials, so review your changes even when no warning appears.


---

**See also:** [Cloud accounts](16-cloud-accounts.md) · [Settings](18-settings.md) · [Collections](11-collections.md) · [Variables and environments](07-variables-and-environments.md)

> **Note:** GitHub sync uses the trusted CA certificates from [Settings › Certificates](18-settings.md#certificates), so it works behind a company proxy that inspects HTTPS. If you turn off **Also trust the system's certificates**, GitHub must be covered by one of your CAs, and a CA file that can't be loaded stops sync until you fix it.
