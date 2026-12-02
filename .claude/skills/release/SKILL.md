---
name: release
description: Cut a new react-native-clamshell release. Checks main, sums up the changes since the last tag, suggests patch, minor or major and asks the maintainer to pick, then bumps the version, tags, publishes the GitHub release and hands the npm publish to the maintainer. Use when the user asks to create, cut, ship or publish a release, or types /release.
---

# Release react-native-clamshell

A release is a version bump commit on `main`, a `vX.Y.Z` tag on that
commit, a GitHub release with the same name, and the same version on
npm. The maintainer picks the bump and runs `npm publish` from their own
machine. You do everything else.

Work in the repository root, on the maintainer's checkout. Never add a
`Co-authored-by` trailer to a commit (see `AGENTS.md`).

The commands below use three shell variables: `START` (the commit you
started from), `LAST` (the previous tag) and `NEW` (the version being
released). Many agent tools run each command in a fresh shell, so write
their values down once you know them and set them again in every
command that uses them.

## Ground rules

- Stop and report at the first check that fails. Do not work around a
  failing check, skip a step, or pass `--force` / `--no-verify`.
- The maintainer chooses the bump. Never tag or publish a version they
  did not pick in this conversation.
- Never handle npm credentials: no `npm login`, password, one-time code
  or token on your side. The maintainer runs those commands.
- Once something is pushed, do not rewrite `main`, and do not move or
  delete a tag or GitHub release, or run `npm unpublish` / `npm
  deprecate`, unless the maintainer asks for it.

## 1. Check that main is ready

```bash
git fetch origin --tags --prune
git status --porcelain                 # must print nothing
git rev-parse --abbrev-ref HEAD        # must be main
git rev-list --left-right --count origin/main...HEAD   # must be 0 and 0
START=$(git rev-parse HEAD)            # keep this for rollback
```

If the tree is dirty, the branch is not `main`, or `main` is ahead of or
behind `origin/main`, stop and tell the maintainer. Do not stash, commit,
pull or reset their work for them.

Check CI on `main`. The workflows have path filters, so a commit that
only touches, say, `.github/dependabot.yml` runs none of them. Look at
the latest push run of each workflow instead:

```bash
gh run list --branch main --event push --limit 30 \
  --json databaseId,workflowName,headSha,status,conclusion \
  --jq 'group_by(.workflowName) | map(.[0]) | .[]
        | "\(.databaseId) \(.workflowName) \(.headSha[0:7]) \(.status) \(.conclusion)"'
```

Each line must be `completed success`. If a run is still going, wait for
it. If one failed, look at why. A known flake (the Android emulator not
booting in time, or Maven Central answering `429`) can be rerun with
`gh run rerun <id> --failed`. Anything else stops the release.

Use the Yarn version from `packageManager` in `package.json`. If
`yarn --version` prints something else, run every `yarn` command below
as `corepack yarn`. Then run the same gate as CI:

```bash
yarn install --immutable
yarn check:generated
yarn lint
yarn test:js
yarn build            # runs typecheck, then bob build into lib/
yarn check:package
```

## 2. Gather the changes

```bash
LAST=$(git describe --tags --abbrev=0 --match 'v[0-9]*')
node -p 'require("./package.json").version'    # must equal ${LAST#v}
git log --reverse --format='%h %s' "$LAST"..HEAD
```

If there are no commits since `$LAST`, there is nothing to release:
say so and stop. If the `package.json` version does not match the last
tag, stop and ask.

Then look at what users of the package will notice. Only the files in
`files` in `package.json` are published, so read the diff of those:

```bash
git diff --stat "$LAST"..HEAD -- src cpp ios android nitrogen nitro.json \
  app.plugin.js '*.podspec' react-native.config.js README.md docs/api.md
git diff "$LAST"..HEAD -- src/index.ts src/specs package.json
```

Read the code diff itself, not only the commit messages. Conventional
commit types are hints: a `chore(deps)` commit that changes
`peerDependencies` or `dependencies` matters to users, and a `feat`
commit that only touches `example/` does not.

## 3. Suggest a bump and ask

While the version is `0.x`, breaking changes go in a minor release:

| What changed | Suggest |
| --- | --- |
| Breaking: removed or renamed exports, changed types or signatures of public functions or hooks, changed default behaviour, narrower `peerDependencies` ranges, dropped platform or React Native version support | minor while `0.x` (`0.1.4` → `0.2.0`); major from `1.0.0` on |
| New capability: new export, hook, option or event, new platform or React Native version supported | minor |
| Everything else: bug fixes, performance, docs, refactors, dev and example dependency bumps, CI | patch |

Suggest `1.0.0` (a major from `0.x`) only when the maintainer has said
the API is ready to be called stable.

Draft the release notes (section 5) before asking, so the maintainer
sees everything in one message:

1. A short summary of what changed, the changes users will notice first.
2. Your suggestion and a one-line reason.
3. The version each choice would produce, for example
   patch `0.1.1`, minor `0.2.0`, major `1.0.0`.
4. The draft release notes.

Then ask which bump to use. In Claude Code, use the `AskUserQuestion`
tool with the three bumps as options, your suggestion first and marked
"(Recommended)", each labelled with its version. Otherwise ask in chat
and wait. If the maintainer edits the notes, use their version.

Before going on, check the chosen version is not on npm already:

```bash
NEW=0.1.1                                  # the version they picked
npm view react-native-clamshell@"$NEW" version
```

This must fail with `E404 No match found for version`. If it prints the
version, that version is taken: tell the maintainer and ask again.

## 4. Bump, commit, tag, push

```bash
NEW=0.1.1                                  # same version as in step 3
npm pkg set version="$NEW"                 # changes only that line
git diff --stat                            # only package.json, 1 line
git commit -am "chore(release): v$NEW"
git tag "v$NEW"
git push origin main
git push origin "v$NEW"
```

Tags are plain (lightweight) tags named `v` plus the version, like
`v0.1.0`. If `git push origin main` is rejected because `main` moved,
undo the local release commit and tag (`git tag -d "v$NEW"` and
`git reset --hard "$START"`; the tree was clean, so this drops only your
commit), tell the maintainer, and start again from step 1.

## 5. Publish the GitHub release

The release name is the tag, for example `v0.1.1`. Notes follow the
style of `v0.1.0`
(<https://github.com/shtefanilie/react-native-clamshell/releases/tag/v0.1.0>):
a heading, one short line per change with an emoji in front, and a
"Full Changelog" link. The shape, with made-up changes:

```markdown
## What's changed

- ✨ Adds a throttle option for angle updates
- 🐛 Fixes posture flicker on rotation
- 🛠️ Updates Nitro Modules to 0.37.2

**Full Changelog**: https://github.com/shtefanilie/react-native-clamshell/compare/v0.1.0...v0.1.1
```

- Write for people who use the library. Leave out CI, test, example-app
  and dev-dependency changes, unless that is all there is; then use one
  line such as `- 🛠️ Updates dependencies and tooling`.
- Keep each line short, start it with a verb, and merge related commits
  into one line.
- Emoji: ⚠️ breaking change (put these first and say what users must
  change), ✨ feature, 🐛 fix, 💨 performance, 🔄 refactor, 📚 docs,
  🛠️ dependencies and other changes.

Write the notes to a temporary file outside the repository, then:

```bash
gh release create "v$NEW" --verify-tag --title "v$NEW" --notes-file <notes-file> --latest
gh release view "v$NEW" --json url,tagName,name
```

## 6. Hand the npm publish to the maintainer

`npm publish` does not build the package (there is no `prepare` or
`prepack` script), so build from the tagged commit and check what will
be published:

```bash
git rev-parse HEAD "v$NEW^{commit}"   # both lines must match
yarn build
yarn check:package
npm publish --dry-run                  # shows the version and tarball contents
```

The dry run needs no npm login. It must end with
`+ react-native-clamshell@$NEW` after a line saying it publishes to
`https://registry.npmjs.org/` "with tag latest and public access". Look
over the file list for anything that should not ship. npm also warns
that it auto-corrected `repository` in `package.json`; that warning is
harmless. Then ask the maintainer to publish. They need a
terminal they can type in, because npm may ask them to sign in or enter
a one-time code:

```bash
npm whoami      # if this fails, they run `npm login` first
npm publish
```

In the Claude desktop app you can start the command in their Terminal
panel so they can answer npm's prompts there. Otherwise give them the
command and wait for them to say it finished. Never type a password or
code for them.

When they say it is done, confirm it (npm can take a minute to show a
new version):

```bash
npm view react-native-clamshell@"$NEW" version
npm view react-native-clamshell dist-tags.latest
```

If the publish failed, the tag and GitHub release stay as they are. Fix
the cause and run `npm publish` again from the same commit.

## 7. Report

Tell the maintainer the version, the GitHub release URL, and the npm
page (`https://www.npmjs.com/package/react-native-clamshell/v/$NEW`).
