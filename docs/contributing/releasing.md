# Releasing

A release is made by merging a pull request. Nobody bumps a version or pushes a tag by hand: one workflow opens the
release PR, and merging it builds the archives, publishes the GitHub release, copies it to the public repository
people download from, updates Homebrew and deploys the website. A person can do all of it in the GitHub web
interface, and an agent with `gh` (see [Working with AI agents](agents.md)).

## Versions

ludwie follows [semantic versioning](https://semver.org). The version lives in one place, `version` under
`[workspace.package]` in the root `Cargo.toml`, and every crate that says `version.workspace = true` has it.
(earshot keeps a version of its own, and `xtask` is never released.)

Before 1.0, the minor version is the one that may break things:

| bump | from 0.4.2 | for |
|---|---|---|
| `patch` | 0.4.3 | fixes, and changes that leave scripts, saved songs, the HTTP API and the MCP tools working as they did |
| `minor` | 0.5.0 | new features, and anything that changes the script language, the song format, the API or the tools (the changelog says how) |
| `major` | 1.0.0 | the promise that none of that breaks again without a major version; a decision, not a routine bump |

An exact version works too: `0.5.0-rc.1` makes a pre-release, which GitHub does not mark as the latest, so the
install scripts keep installing the last full release (`LUDWIE_VERSION=0.5.0-rc.1` installs the pre-release).
Homebrew and the website stay on the last full release as well.

## Commit messages are the changelog

Pull requests are squash-merged, and the PR title becomes the commit message on `main`, so the title has to be a
[Conventional Commit](https://www.conventionalcommits.org): `type(scope): what changed`, with `!` after the type or
scope for a breaking change. The `pr title` check enforces it. When a release is prepared, git-cliff (`cliff.toml`)
sorts the commits since the last tag into the sections of `CHANGELOG.md`:

| title | section |
|---|---|
| `feat(script): add euclid() to patterns` | Added |
| `fix(server): keep the session when a render fails` | Fixed |
| `fix(security): ...` | Security |
| `perf(render): mix the stems in parallel` | Changed |
| `docs: a chapter on swing` | Documentation |
| `refactor`, `test`, `build`, `ci`, `chore` | left out, unless breaking (`refactor!: ...`), which goes to Changed |

Breaking changes are marked **Breaking:** in their section. The `(#123)` that GitHub adds at the end of a title is
left out, because the people who read the notes cannot open the pull requests, and so are changes to the maintainers'
private notes (`docs(private): ...`).

## Notes for people

A release's notes start with a few short paragraphs for the people who use ludwie. They say what is new and what it
lets people do, the biggest change first. Put them under `## [Unreleased]` in `CHANGELOG.md`, before any `###`
heading. One `docs:` pull request adds them, and it merges before the next release starts
([Every day](#every-day)). Write them from the changes since the last release (`git log` from its tag) and the
descriptions of their pull requests. Write for someone who makes music, not for an engineer: what they can do now and
how it sounds, not how it works. Check them with `scripts/ste-lint.py` of the plain-English skill
(`.claude/skills/asd-ste100`) before the pull request goes out. Some changes need people to act, such as a setting
that moves or a script that breaks. Such a change also gets a line under `### Upgrading`, in the pull request that
makes it.

A release can go out while such a pull request is open. Then git can merge its line into the section of that release,
where the next release does not find it. CI stops the pull request before it merges and says how to move the line back
under `## [Unreleased]` (`scripts/ci/released-notes.sh`). CI also stops every other change to the notes of a released
version, and to its link at the end of the file. The one exception is the lines of
[what merged while a release waited](#what-merges-while-a-release-waits), which the next release PR adds.

The release keeps what is under Unreleased at the top of its section and adds the generated lists under the headings
of the same name. The GitHub release and the [What's new](../changelog.md) page show the paragraphs and headings
people wrote first. They fold the lists away under **Every change in X.Y.Z**. A release without paragraphs shows its
lists as they are, so missing paragraphs never stop a release. `cargo xtask docs` writes the What's new page from
`CHANGELOG.md` each time it builds the book. The page starts at version 0.18.0 and leaves out the lists of changes to
the docs, which the GitHub release keeps.

## What merges while a release waits

A release PR gets its notes when the workflow makes its branch: git-cliff's lists of the changes since the last tag.
Then the PR waits for its checks and the merge queue. The pull requests that merge into `main` in that time go out in
the release too, because `release.yml` tags the commit that it builds. `scripts/ci/late-notes.sh` lists those changes.
It asks GitHub where the branch of the release PR starts. Then it gives git-cliff's lines for the commits after that
point, up to the commit of the release.

- *release notes* in `release.yml` adds these lines to the notes of the GitHub release when it publishes the release
  (`cargo xtask release notes --late`).
- The next release PR adds them to the release's section of `CHANGELOG.md`, and with it to the
  [What's new](../changelog.md) page (`cargo xtask release prepare --late`). It does this for the last five releases,
  and it does not add a line that a section has already.
- The check of the released notes (`scripts/ci/released-notes.sh`) lets lines into a released section only when
  `late-notes.sh` lists each of them for that release.

Do not add these lines by hand: the sections of released versions change only through a release PR. A step of its own
makes the lists, because that step has GitHub's token. Only git, git-cliff and gh run in it. Cargo runs the build
scripts of the dependencies, so it runs in the next step, without the token.

## Every day

ludwie releases itself every day when `main` has something to release. At 16:17 UTC (03:17 the next morning in Sydney
in summer), `daily-release.yml` asks `cargo xtask release next` what the commits since the last release tag call for,
from their titles, by the rules of [Versions](#versions). A release builds ludwie and checks it on macOS and Windows on
ludwie's own Mac and Windows machines. One check still runs on GitHub's Mac: the one that opens the Mac app (the
`macOS app` job of `packages.yml`), because it needs a desktop session. Of the minutes the month includes, a release
spends that check's and those of its Linux jobs.

| since the last release | releases |
|---|---|
| a breaking change (`type!:`, or a `BREAKING CHANGE:` footer) | the next minor version before 1.0, the next major from 1.0 |
| a feature (`feat`) | the next minor version |
| a fix or a change of performance (`fix`, `perf`) | the next patch |
| only docs, refactors, tests, builds, CI and chores | nothing: no release that day |

When it is a version, the workflow starts `release-pr.yml` with it (step 1 below), turns on auto-merge for the release
PR, and waits until GitHub's merge queue has merged it once *ci ok* passes. The merge changes `Cargo.toml` on `main`,
which starts `release.yml`, which publishes the release (step 4); the workflow starts `release.yml` itself only when no
run of it started for the merge. Auto-merge is turned on by the release App
([Secrets and settings](#secrets-and-settings) says what it is): the merge queue never took a release PR whose
auto-merge the workflow's own `GITHUB_TOKEN` had turned on. When *ci ok* has passed and the queue has not taken the PR
within 15 minutes, or the queue lets it go without merging it, the run stops and says why. A run of the release PR
that waits for someone to approve it, such as the check of its title when the workflow's own token opened the PR, the
workflow approves as it comes.

- `gh workflow run daily-release.yml -f dry_run=true` says what it would release, and releases nothing.
- A release PR an earlier run left open (its checks failed, or the merge queue did not merge it) is closed, and this
  run's release starts from `main` as it is.
  One opened in the last 20 hours may be someone's release by hand, so this run's release waits for it instead.
- When the version on `main` has its section in `CHANGELOG.md` but no release (its `release.yml` failed), the run
  starts `release.yml` again, and nothing new goes out until that version has.
- A failed run says why, and GitHub emails it, as any failed workflow.

`gh workflow disable daily-release.yml` stops the scheduled releases, and `gh workflow enable daily-release.yml` starts
them again. Releasing by hand, below, works the same with or without them.

## Making a release

1. **Start it.** From the command line:

   ```sh
   gh workflow run release-pr.yml -f bump=minor
   ```

   or in the web interface: Actions, *release pr*, *Run workflow*. The workflow runs
   `cargo xtask release prepare minor`, which changes four things and adds a fifth: the version in `Cargo.toml` (and
   the `version = "..."` of path dependencies between workspace crates, which `cargo add --path` writes), the
   workspace entries in `Cargo.lock`, `CHANGELOG.md`, where Unreleased becomes `## [0.5.0] - <today>` with the notes
   from git-cliff and the sections of the last five releases completed with
   [what went out in them late](#what-merges-while-a-release-waits), the version of the Claude Code plugin in
   `skills/.claude-plugin/plugin.json`, and the songs 0.5.0 saves with a song's folder and its history, in
   `crates/ludwie/tests/compat/v0.5.0/`, which every later release has to open
   ([saved songs keep opening](../engineering/song-model.md#saved-songs-keep-opening)). It commits that to the branch
   `release/v0.5.0` through GitHub's API, so that GitHub signs the commit (`main` accepts only signed commits), and
   opens the PR **release: v0.5.0**, with the notes in its description.

2. **Let CI run.** The workflow starts CI on the release branch itself (`gh workflow run ci.yml --ref
   release/v0.5.0`), as a `/ci` comment does on any other pull request. On a release branch CI runs its Linux checks
   and the updater check, and leaves the rest of macOS and Windows to the merge queue: a release changes `Cargo.toml`
   and the plugin's manifest, so the merge queue tests the release on macOS and Windows, builds the whole app there and
   checks the packages, once, on the code that merges, rather than once on the release branch and again in the queue.
   The PR shows the run as one check, *ci ok*, which links to the run and its jobs. If it is missing, run that command
   yourself.
   The release App opens the PR, so GitHub starts the check of its title as it does for a person's PR. Without the App
   the workflow opens the PR with its own token, and the title check then waits for approval (*Approve and run* on its
   page, or `gh api -X POST repos/ludwieapp/ludwie/actions/runs/<id>/approve`), which the scheduled release gives
   itself.

3. **Read the notes, then merge.** To reword them, edit `CHANGELOG.md` on the release branch. Merge the PR once
   *ci ok* passes.

4. **The release builds itself.** The merge changes `Cargo.toml` on `main`, which starts `release.yml`:

   - *plan* decides whether this commit is a release: it is on `main` and is the merge of the release PR,
     `CHANGELOG.md` has a section for the version in `Cargo.toml`, and there is no published release for it yet. The
     merge queue merges one pull request at a time (`scripts/github-setup.sh`), so the merge of the release PR is a
     push of its own, and the newest commit of that push;
   - *web studio* builds the WebAssembly studio once, for every archive;
   - *build* runs `cargo xtask dist --target <target>` on one runner per target (below; the macOS and Windows ones
     on [ludwie's release machines](#the-release-machines)), on Linux
     `cargo xtask dist --target <target> --headless` and `scripts/package/linux.sh` too, which makes the `.deb`,
     `.rpm` and AppImage, and on Windows `scripts/package/windows.ps1`, which makes the installer with WiX;
   - *macOS app* puts each Mac build into ludwie.app and a disk image of its own, one for Apple silicon and one for
     Intel, with `scripts/package/macos.sh`, signing and notarizing them when the Apple secrets below are set;
   - *release notes* writes the notes: `cargo xtask release notes 0.5.0`, with the changes that merged while the PR
     waited ([What merges while a release waits](#what-merges-while-a-release-waits)), and install instructions;
   - *publish* checks that each build uploaded only its own archives and that they match their `.sha256`, writes
     `SHA256SUMS` for the archives and the install scripts, signs a build provenance attestation for them, creates
     the release as a draft, uploads the files, and publishes it, which creates the tag `v0.5.0` on the merge commit;
   - *homebrew tap* updates `Formula/ludwie.rb` in `devlato/homebrew-tap`;
   - *site* deploys the website with the new version, changelog and docs.

   No job in `release.yml` restores a cache: everything a release links is built or downloaded (and checked) in
   that run, so nothing another workflow wrote into the Actions cache can end up in an archive. *publish* and
   *homebrew tap*, which hold the tokens, run no cargo at all, and run in the environment `release`, which only
   `main` and the hotfix branches may use. When `RELEASE_REVIEWERS` was given to `scripts/github-setup.sh`, the run
   waits at *publish* until one of them approves it (*Review deployments* on the run's page).

   When the run ends, GitHub starts `public-copy.yml`, which copies the release to the public repositories: this
   repository is private, so people download ludwie, and installs look for their updates, there.

5. **Check it.** [Verifying a release](#verifying-a-release) below.

To see what `release prepare` would do without opening a PR, run it locally and look at the diff, then throw it
away: `cargo xtask release prepare minor && git diff`, then `git checkout -- .`.

## What a release contains

| file | what |
|---|---|
| `ludwie-0.5.0-<target>.tar.gz` (`.zip` on Windows) | the programs, the web studio and the docs that go with them |
| `ludwie-0.5.0-<target>-headless.tar.gz` (Linux) | the same without the studio window, for servers |
| `ludwie-0.5.0-aarch64-apple-darwin.dmg`, `ludwie-0.5.0-x86_64-apple-darwin.dmg` | ludwie.app for Apple silicon and for Intel Macs, to drag to Applications |
| `ludwie-0.5.0-x86_64-pc-windows-msvc.msi` | the Windows installer: the programs on the user's `PATH` and the studio in the Start menu |
| `ludwie-0.5.0-<target>.deb`, `.rpm`, `.AppImage` (Linux) | packages for Debian and Ubuntu, Fedora and its relatives, and any distribution, with the studio in the app menu |
| `install.sh`, `install.ps1` | the install scripts, which `releases/latest/download/install.sh` points at |
| `SHA256SUMS` | the SHA-256 of every archive and both install scripts; the install scripts check downloads against it |

Each archive unpacks into a directory of the same name, laid out the way `ludwie` looks for its files:

```text
ludwie-0.5.0-aarch64-apple-darwin/
  bin/ludwie
  bin/ludwie-packs
  share/ludwie/web/        the web studio; ludwie finds it at <its own directory>/../share/ludwie/web
  README.md  LICENSE  CHANGELOG.md
```

| target | built on | archives |
|---|---|---|
| `aarch64-apple-darwin` | the release Mac (`macos-latest` without it) | the studio and the ears |
| `x86_64-apple-darwin` | the release Mac (`macos-latest` without it), cross-compiled | no ears: ort has no ONNX Runtime for Intel Macs |
| `x86_64-unknown-linux-gnu` | `ubuntu-24.04` | the studio and the ears, and a `-headless` one; glibc 2.38 or newer |
| `aarch64-unknown-linux-gnu` | `ubuntu-24.04-arm` | the same |
| `x86_64-pc-windows-msvc` | the release Windows machine (`windows-latest` without it), cross-compiled from Arm64 | experimental, no ears |

Without the ears, verdicts use meters and music theory. `xtask/src/dist.rs` says which targets leave them out
(`NO_EARS`): ort has no ONNX Runtime for Intel Macs, and its Windows ONNX Runtime always links DirectML and
DirectX 12, which nobody has run yet. The `-headless` Linux archives, `ludwie-0.5.0-<target>-headless.tar.gz`,
leave out the studio window, so they need neither ALSA nor a display; they still contain the web studio, which
`ludwie serve` serves. `install.sh` picks the headless archive when ALSA's `libasound.so.2` is missing, or with
`--headless`.

The Windows build is experimental: when it fails, the release goes out without it, and the install script tells
people on Windows that there is no build for them. The Linux builds cannot target an older glibc: the ONNX Runtime
library they link was itself built against glibc 2.38.

The archives do not include ffmpeg, the sample packs or the listening models. `ludwie setup` downloads the packs
and models; ffmpeg is optional.

## Verifying a release

```sh
gh release view v0.5.0
gh release download v0.5.0 --pattern 'ludwie-0.5.0-aarch64-apple-darwin.tar.gz' --pattern SHA256SUMS
shasum -a 256 --check --ignore-missing SHA256SUMS
gh attestation verify ludwie-0.5.0-aarch64-apple-darwin.tar.gz --repo ludwieapp/ludwie \
  --signer-workflow ludwieapp/ludwie/.github/workflows/release.yml --source-ref refs/heads/main
```

The checksum says the file is the one that was uploaded. The attestation says more: that the archive was built by
`release.yml` in `ludwieapp/ludwie`, from a specific commit on `main`, on GitHub's runners. `gh attestation verify`
checks its Sigstore signature and prints the workflow and the commit. Without `--signer-workflow` and
`--source-ref` it would accept a build by any workflow on any branch of the repository. A hotfix release is built
from its branch, `--source-ref refs/heads/hotfix/v0.5.1`; the release notes give the command with the right one.

The installers come with the release and are in its checksums, so `curl ... releases/latest/download/install.sh`
now installs the new version:

```sh
gh release download v0.5.0 --pattern install.sh --pattern SHA256SUMS --clobber
shasum -a 256 --check --ignore-missing SHA256SUMS
```

## The website

The site is on [ludwie.com](https://ludwie.com). `site.yml` builds it with `cargo xtask site`,
without a cache or secrets, and hands it to a deploy job that does nothing but upload it to Cloudflare, in the
environment `site`, as the static assets of the Worker that `site/wrangler.toml` describes, with its custom domain.
It deploys once the repository variable `SITE_URL` gives the address
(`gh variable set SITE_URL --body https://ludwie.com`) and the Cloudflare secrets below are set. Until then
it builds and checks the site and deploys nothing. It deploys `main`:

- after a release, in a run `release.yml` starts once the release is out (a run of its own, as a workflow it called
  would get none of the environment's secrets);
- on pushes to `main` that change `docs/`, `site/`, `CHANGELOG.md` or the install scripts, so the docs follow
  `main` (except the merge of a release PR, which waits for the release, so that the site never shows a version
  that cannot be downloaded yet);
- by hand: `gh workflow run site.yml`.

Pull requests build the site and deploy nothing: a preview would run the Cloudflare token next to a branch nobody
has reviewed yet.

A deploy also serves the builds of the studio that earlier deploys replaced in the last 72 hours. A page left open
keeps finding the files of its own build, which it starts the engine and the visualizer from long after it loaded.
The studio's page and the radio's name the scripts those helpers start from by names with a hash of what they hold
(`ludwie-engine_loader-<hash>.js`), which `cargo xtask web` and `cargo xtask site` write into the pages' meta tags, and
the engine starts its copies from the script it was started from. So a page asks only for the scripts of its own
build. The same scripts are also served under their plain names (`ludwie-engine_loader.js`), which start the newest
build, for pages from before the scripts had names with a hash. `cargo xtask site` stops a site whose pages name
another build, or a script that their build does not list, or whose newest build names a script by its plain name.
`cargo xtask site` lists the build it made in `/studio/builds.json`. Before the deploy, `cargo xtask keep-builds`
reads the list that the live site serves, downloads the files of each build it keeps from the site, checks each
against its size and SHA-256, and adds the files and their builds to the new site and its list. A file that is gone or
does not match stops the deploy. `gh workflow run site.yml -f fresh=true` deploys the new build alone, for a list on
the site that is broken.

`cargo xtask site` fills in `{{version}}` (from `Cargo.toml`), `{{site_url}}` and `{{repo_url}}` in the files of
`site/`. The install commands on the site point at the release's own `install.sh` and `install.ps1`, so they work
wherever the site is served.

## Secrets and settings

| secret | environment | used by | without it |
|---|---|---|---|
| `CLOUDFLARE_API_TOKEN` | `site` | `site.yml` | the site is built but not deployed (a notice says so) |
| `CLOUDFLARE_ACCOUNT_ID` | `site` | `site.yml` | the same |
| `HOMEBREW_TAP_TOKEN` | `release` | `release.yml` | the Homebrew formula is not updated |
| `RELEASE_APP_KEY`, and the variable `RELEASE_APP_CLIENT_ID` | `release-pr` | `release-pr.yml`, `daily-release.yml` | the scheduled release stops before it opens a release PR, which the merge queue would not take; `release-pr.yml` opens the PR with the workflow's own token, which it may do only where workflows may open pull requests, and the check of its title waits for approval |
| `MACOS_CERTIFICATE`, `MACOS_CERTIFICATE_PASSWORD` | `release` | `release.yml` | the Mac app is signed ad hoc, and macOS asks before opening it |
| `MACOS_NOTARY_KEY`, `MACOS_NOTARY_KEY_ID`, `MACOS_NOTARY_ISSUER` | `release` | `release.yml` | the Mac app is signed but not notarized, so macOS still asks |
| `PUBLIC_COPY_APP_KEY`, and the variable `PUBLIC_COPY_APP_CLIENT_ID` | `release` | `public-copy.yml` | no release and no docs reach the public repositories, so nobody can download the release |

Each secret lives in an environment, not in the repository, so it reaches only the job that needs it, and only when
that job runs on `main` (or, for `release`, a hotfix branch): a workflow pushed to some other branch cannot read it.
Set each one with `gh secret set <NAME> --repo ludwieapp/ludwie --env <environment>`, which reads the value from
standard input.

**Cloudflare.** In the Cloudflare dashboard, *My Profile*, *API Tokens*, *Create Token*: the template *Edit
Cloudflare Workers*, for your account and the zone of the site's domain, with an expiry date. The account ID is on
the *Workers & Pages* overview. The domain in `site/wrangler.toml` has to be a zone on the same account: the first
deploy creates its DNS record and certificate. That first deploy can be made by hand, after `npx wrangler login`:

```sh
cargo xtask site --site-url https://ludwie.com
npx wrangler deploy --config site/wrangler.toml
```

The Worker has a Durable Object, the rooms of the relay between the studio demo and a phone (`site/worker/room.js`):
SQLite-backed, as the Workers Free plan allows, and kept by nothing, so the deploy that first carries it creates its
class from the `[[migrations]]` in `site/wrangler.toml`, and a later one changes it only with a migration of its own.

**Apple.** Both need a membership of the [Apple Developer Program](https://developer.apple.com/programs/). In
Xcode, *Settings*, *Accounts*, *Manage Certificates*, add a **Developer ID Application** certificate, then export it
from Keychain Access as a `.p12` file with a password: `MACOS_CERTIFICATE` is the file in base64
(`base64 -i developer-id.p12 | gh secret set MACOS_CERTIFICATE --repo ludwieapp/ludwie --env release`), and
`MACOS_CERTIFICATE_PASSWORD` its password. For notarization, in [App Store Connect](https://appstoreconnect.apple.com),
*Users and Access*, *Integrations*, *Team Keys*, make a key with the *Developer* role: `MACOS_NOTARY_KEY` is the text
of the `.p8` file it downloads, `MACOS_NOTARY_KEY_ID` its key ID, and `MACOS_NOTARY_ISSUER` the issuer ID above the
list. With all five, the *macOS app* job signs the app and its disk image with the hardened runtime, has Apple
notarize both, and staples the tickets to them, so the app opens without a warning.

**Public copies.** `public-copy.yml` copies each release to the public repositories once a run of `release.yml` ends,
and the public docs (`docs/src`, never another folder of `docs/`), the skills and the Claude plugin marketplace
whenever `main` changes them (`scripts/ci/public-copy.sh` names the repositories). It writes with tokens of a GitHub
App, which may write only to the contents of the repositories it is installed on. In the organisation's settings,
*Developer settings*, *GitHub Apps*, *New GitHub App*: no webhook, the one permission *Contents: Read and write*, and
installable on any account, since the public repositories may belong to another account. Install it on each account
that holds a public repository, with only that repository chosen. A token reaches the repositories of one account, so
the workflow takes one token for each account. `PUBLIC_COPY_APP_CLIENT_ID` is its client ID
(`gh variable set PUBLIC_COPY_APP_CLIENT_ID --repo ludwieapp/ludwie`), and `PUBLIC_COPY_APP_KEY` a private key made
on its page. An app's key does not expire. The copy jobs run on GitHub's machines, which start clean each time, never
on ludwie's own runners, which run every pull request's code. They run in the environment `release`, so with
`RELEASE_REVIEWERS` each copy waits for the same approval as *publish*.

**Homebrew.** Create the repository `devlato/homebrew-tap` (a README is enough). Then a fine-grained personal
access token (GitHub, *Settings*, *Developer settings*, *Fine-grained tokens*) for that repository only, with
*Contents: Read and write*.

**Release PRs.** The release App, *ludwie releases*, is a GitHub App of the organisation, installed on
`ludwieapp/ludwie` alone. In the organisation's settings, *Developer settings*, *GitHub Apps*, *New GitHub App*: no
webhook, the permissions *Contents* and *Pull requests: Read and write*, *Checks* and *Commit statuses: Read-only*,
installable only on this account; then install it with only this repository chosen. `RELEASE_APP_CLIENT_ID` is its
client ID (`gh variable set RELEASE_APP_CLIENT_ID --repo ludwieapp/ludwie --env release-pr`), and `RELEASE_APP_KEY` a
private key made on its page (`gh secret set RELEASE_APP_KEY --repo ludwieapp/ludwie --env release-pr < key.pem`). An
app's key does not expire. `release-pr.yml` opens the release PR as the App, so that GitHub starts the PR's checks as
it does for a person's. `daily-release.yml` turns on auto-merge as the App: GitHub's merge queue never took a release
PR whose auto-merge the workflow's own token had turned on (v0.20.0 and v0.20.1, December 2026), and it took a pull
request whose auto-merge the App turned on. Each workflow makes the App's token in the step that needs it, for this
repository alone and only its contents and pull requests.

Fine-grained tokens expire, after a year at most. When one has, the job that uses it fails with a 401; make a new
token and set the secret again.

The repository settings that the release depends on (squash merges with the PR title, the ruleset that requires *ci
ok* on `main` through the merge queue, the ones that keep `v*` tags from being moved or deleted and let only admins
push `hotfix/*` branches, immutable releases, the three environments, and permission for workflows to open pull
requests, which `release-pr.yml` needs without the release App) are made by `scripts/github-setup.sh`. The
organisation or the enterprise can forbid workflows to open pull requests in all of its repositories (*Policies*,
*Actions*, *Workflow permissions*): the script then says so, and `release-pr.yml` needs the release App until that
policy allows it. Run it once the repository exists, and again after it moves to another owner or plan. Running it
again is harmless: it puts back any setting that moved away from what it says. Two of its variables change how
releases work:

- `RELEASE_REVIEWERS=devlato` makes every release wait for that person's approval before *publish* runs. Without it,
  merging a release PR releases.
- `REVIEWS=1` requires an approving review on every pull request. It also stops workflows from opening (and so from
  approving) pull requests, so `release-pr.yml` then needs the release App.

An approval only means a person looked if the person is the only one holding their token. An agent that works with
the maintainer's own `gh` login can approve as the maintainer; give agents a token or an account of their own.

## The release machines

The macOS and Windows jobs of `release.yml` run on ludwie's own machines: a Mac, and a Windows machine (Windows 11
on Arm, which builds the x64 release as GitHub's machines do). Two repository variables name them:

| variable | label | what runs there |
|---|---|---|
| `MAC_RELEASE_RUNNER` | `ludwie-mac-release` | the two Mac builds, then *macOS app*, which signs and notarizes |
| `WIN_RELEASE_RUNNER` | `ludwie-win-release` | the Windows build and its installer |

When a variable is empty, its jobs run on GitHub's `macos-latest` or `windows-latest`, as before. So when a release
machine is down, emptying its variable lets a release go out.

The same computers run the macOS and Windows checks of pull requests, but each release runner runs in an account of
its own, which runs nothing else, and the CI accounts cannot read or change its files. The release runners belong to
the organization's runner group `release`, which only `release.yml` on `main` may use: a workflow of a pull request,
or of another branch, cannot get them. A release job starts from a clean checkout, as on GitHub's machines, and the
job that signs takes its certificate into a keychain of its own, which it deletes at its end. Apple's intermediate
certificate that issued it (`packaging/macos/DeveloperIDG2CA.cer`, as Apple publishes it) goes into that keychain too:
our release Mac's keychains do not have it, and without it the signing tools find no valid certificate there. GitHub's
Macs do not need it, as the job signed there before it was added.

To check a change to the release machines before a real release uses them, run the release without publishing:

```sh
gh workflow run release.yml -f dry_run=true
```

It builds the version on `main`, released or not, signs and notarizes the Mac app, and writes the release notes.
It publishes nothing and makes no tag. The run keeps its archives for three days (the run's page, *Artifacts*).

## Homebrew

```sh
brew install devlato/tap/ludwie
```

The formula is rendered from `scripts/homebrew/ludwie.rb.tmpl`: the release workflow fills in the version and the
checksums from `SHA256SUMS` and pushes `Formula/ludwie.rb` to the tap. It installs the archive with the studio
window on macOS (Apple silicon and Intel) and Linux; on Intel Macs its caveats say that the build has no ears.

## When a release fails

**A build failed.** Nothing was published and no tag exists. Fix the cause in a normal pull request, then start
the release again by hand: `gh workflow run release.yml`. It builds `main` as it is then, so the release includes
the fix. (The workflow starts by itself only for changes to `Cargo.toml` or `CHANGELOG.md`, and the
[scheduled release](#every-day) starts it again on its next run.)

**Publishing failed halfway.** A draft release may be left over; the next run of `release.yml` deletes it and
publishes again.

**Only Windows failed.** It is experimental, so the release is out without its archive. Fix it, and it is in the
next release.

**The Homebrew or site job failed.** The release itself is out. Rerun the failed jobs:
`gh run rerun <run id> --failed`.

**The public copy failed.** The release is out in this repository, but not where people download it. Start the copy
again with `gh workflow run public-copy.yml`: it copies whatever the public repositories lack.

## Rolling back

A published release stays published: people have downloaded it, and the formula points at it. Do not delete it or
move its tag. To stop handing it out while a fix is on its way:

```sh
gh release edit v0.5.0 --prerelease     # the install scripts stop picking it
gh release edit v0.4.3 --latest         # releases/latest points at the previous one again
```

then the same with `--repo` in each public repository (`scripts/ci/public-copy.sh` names them), where installs
look for their updates. Revert the formula commit in `devlato/homebrew-tap`, and roll the site back in the
Cloudflare dashboard (*Workers & Pages*, the project, *Deployments*, *Rollback* on the deployment before). The fix
itself goes out as the next patch release.

## Hotfix releases

A fix usually ships with a patch release from `main`. When `main` already has changes that should not go out yet,
release the fix from the last tag instead:

```sh
git fetch --tags
git switch -c hotfix/v0.5.1 v0.5.0
git cherry-pick <the fix's commit on main>
cargo xtask release prepare patch
git add --update && git commit -m "release: v0.5.1"
git push -u origin hotfix/v0.5.1
gh workflow run ci.yml --ref hotfix/v0.5.1          # wait for "ci ok"
gh workflow run release.yml --ref hotfix/v0.5.1
```

Only admins can create and push `hotfix/*` branches (a ruleset), and `release.yml` releases from no other branch
but `main`. The release is built and tagged on the hotfix branch; the site is only deployed from `main`. Then bring the
version and the changelog back to `main`: open a pull request that cherry-picks the release commit, keeping
0.5.1's section under Unreleased.

[The release machines](#the-release-machines) take only `release.yml` on `main`. Before you start the release, give
the runner group `release` the hotfix branch too, and take it away when the release is out. Only an organization
owner can change the group:

```sh
group=$(gh api orgs/ludwieapp/actions/runner-groups --jq '.runner_groups[] | select(.name == "release") | .id')
main=ludwieapp/ludwie/.github/workflows/release.yml@refs/heads/main
hotfix=ludwieapp/ludwie/.github/workflows/release.yml@refs/heads/hotfix/v0.5.1
gh api -X PATCH "orgs/ludwieapp/actions/runner-groups/$group" -F restricted_to_workflows=true \
  -f "selected_workflows[]=$main" -f "selected_workflows[]=$hotfix"
# when the release is out:
gh api -X PATCH "orgs/ludwieapp/actions/runner-groups/$group" -F restricted_to_workflows=true \
  -f "selected_workflows[]=$main"
```

If you do not, the macOS and Windows jobs wait for a runner that never takes them.
