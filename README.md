# incus-spawn-templates

Community template images and tool definitions for [incus-spawn](https://github.com/Sanne/incus-spawn).

These extend isx's built-in `tpl-minimal` with project-specific environments that include pre-cloned repositories, build tools, and primed dependency caches.

`tpl-dev` and `tpl-java` live here too. They used to ship with isx, which now marks its own copies deprecated and will drop them ([#1195](https://github.com/Sanne/incus-spawn/issues/1195)). The definitions here have the same names and contents, so with this directory on your search path they replace the built-ins without the deprecation warning, and templates you already built stay in sync.

## Setup

Add this directory as a search path in `~/.config/incus-spawn/config.yaml`:

```yaml
searchPaths:
  - /path/to/incus-spawn-templates
```

The templates here need isx 0.6.1 or later: `tpl-quarkus`, `tpl-infinispan` and `tpl-isx-base` use the `graalvm` tool that isx ships from that release on (GraalVM Community Edition).

Then build and branch:

```shell
isx build tpl-quarkus
isx branch my-feature --from tpl-quarkus
```

## Templates

| Template | Parent | Description                                                          |
|----------|--------|----------------------------------------------------------------------|
| `tpl-dev` | `tpl-minimal` | Podman, GitHub CLI, Starship, tmux                                   |
| `tpl-java` | `tpl-dev` | JDK 25 + Maven                                                       |
| `tpl-mydev` | `tpl-java` | Shared layer under the project templates: Claude Code, tig           |
| `tpl-quarkus` | `tpl-mydev` | Quarkus + quickstarts source, Podman, GraalVM, mvnd                  |
| `tpl-quarkus-ide` | `tpl-quarkus` | Quarkus source indexed for `idea-backend`                            |
| `tpl-quarkus-qraven` | `tpl-mydev` | `tpl-quarkus` built with [QRaven](https://github.com/FroMage/qraven) instead of Maven (experimental) |
| `tpl-qraven` | `tpl-mydev` | QRaven's own source, built, with GraalVM and an unbuilt Quarkus clone to try a change on |
| `tpl-hibernate-orm` | `tpl-mydev` | Hibernate ORM source indexed for `idea-backend`, Podman, Gradle      |
| `tpl-hibernate-reactive` | `tpl-hibernate-orm` | Hibernate Reactive source (includes ORM)                             |
| `tpl-tamboui` | `tpl-mydev` | Tamboui TUI framework source, Gradle, `idea-backend`, selected skills |
| `tpl-isx-base` | `tpl-java` | incus-spawn and its sibling repos, GraalVM, the appliance kernel's build tools |
| `tpl-isx-claude` | `tpl-isx-base` | Claude Code, herdr, zmx; opens in Claude |
| `tpl-isx-review` | `tpl-isx-claude` | Reviews isx changes through a read-only GitHub account: it cannot push |
| `tpl-graalvm-dev` | `tpl-dev` | GraalVM development — `mx`, labsjdk, the `oracle/graal` source |
| `tpl-openjdk` | `tpl-minimal` | OpenJDK development — Fedora's `java-latest-openjdk`, `jtreg`, `gtest`, `jmh`, Capstone, `ccache`, Skara, `openjdk/jdk` source |
| `tpl-leyden` | `tpl-openjdk` | OpenJDK Project Leyden (`premain` branch in `~/leyden`) |

Most templates inherit the `tpl-java` chain, which provides JDK 25, Maven, Podman, GitHub CLI, Starship, and tmux. That chain has no Claude Code: the templates under `tpl-mydev` get it from there, `tpl-isx-claude` and `tpl-isx-review` from `tpl-isx-claude`, and `tpl-graalvm-dev` has none.

### Building Quarkus with QRaven

`tpl-quarkus-qraven` is `tpl-quarkus` with one difference: its clone of Quarkus is built by
[QRaven](https://github.com/FroMage/qraven), from the `qraven` tool in `tools/`, instead of Maven.
QRaven reads the same poms and installs the same artifacts to `~/.m2`. Measured once on a
32-core host, it built all of Quarkus in about half the time of the Maven build, and after an
edit to one extension it rebuilt that extension and everything depending on it in under 10
seconds, where Maven took 40. When nothing changed it is done in about a second. In a branch,
rebuild after a change or a `git pull` with:

```shell
qraven --incremental
```

QRaven runs no tests, so run those with `mvn` or `mvnd` as before; Maven finds the classes up to
date. `isx update-all --prime` rebuilds the template's clone the same way.

It is experimental because QRaven is young and does not yet do everything the Maven build does:
its README lists the plugins it leaves out, and its issue tracker the differences found so far.
For a result that must match Quarkus' own CI, build with Maven in `tpl-quarkus`. Do not run a
whole `mvn install` over a tree QRaven built without a `git clean -xfd` first: the one tried
failed to compile sources QRaven had generated. Running a module's tests with `mvn` is fine.

A full QRaven build of Quarkus needs about 10 GB of memory, which the `qraven` tool declares, so
isx warns when a branch gets less. QRaven takes more when the box has more: 13 to 18 GB at its
peak on a 51 GB box, about twice what Maven's build did, without building faster.

To try another QRaven release, set the tool's `version` in a template of your own:
`- qraven: {version: "1.12"}`. It may inherit `tpl-quarkus-qraven` or `tpl-qraven`: its build
installs the tool again at that version.

To work on QRaven itself, use `tpl-qraven`: QRaven's source in `~/qraven`, built and installed to
`~/.m2`, the released `qraven` to compare against, and a Quarkus clone that is left unbuilt, since
building it is the test. The agent instructions there say how to run the checkout's own build.

### Working on GraalVM

`tpl-graalvm-dev` is ready to build on first shell — `mx`, a JVMCI-enabled labsjdk in
`/opt/jdks` (already `JAVA_HOME`), and the `oracle/graal` source, with the shell opening
in `~/graal`:

```shell
isx branch graal-work --from tpl-graalvm-dev
cd compiler && mx build
```

It hangs off `tpl-dev` rather than `tpl-java` on purpose: graal has to be built against the
labsjdk, and `JAVA_HOME` can only be set once across a template chain.

To build against a different JDK, override the `labsjdk` tool's `jdk_id` parameter (any id
from `mx fetch-jdk --list`) in your own template.

`mx` validates TLS in Python rather than through the JVM truststore, so the `mx fetch-jdk`
step in this build is also a good check that the isx MITM proxy's certificates satisfy
OpenSSL 3.5+ strict verification.

### Working on OpenJDK

`tpl-openjdk` gives you a disposable OpenJDK mainline (`~/jdk`) environment with Fedora's
`java-latest-openjdk` as boot JDK, `jtreg`, `gtest`, `jmh` JARs (`/opt/jmh`), Capstone
disassembly (`capstone-devel`), `ccache`, Skara (`git jcheck`, `git webrev`, `git pr`),
`perf`/`gdb`/`strace`, and `pandoc`/`graphviz` for `make docs`. It hangs off `tpl-minimal`
rather than `tpl-java` so an older JDK 25 never sits on `PATH` or `JAVA_HOME`.

```shell
isx branch jdk-work --from tpl-openjdk
cd ~/jdk
CC=/usr/bin/gcc CXX=/usr/bin/g++ bash configure \
  --with-boot-jdk=/usr/lib/jvm/java-latest-openjdk \
  --with-jtreg=/opt/jtreg \
  --with-gtest=/opt/gtest \
  --with-jmh=/opt/jmh \
  --with-hsdis=capstone --enable-hsdis-bundling \
  --enable-ccache
make images
make test TEST=tier1
make test TEST="micro:java.lang.reflect" MICRO="FORK=1;WARMUP_ITER=2"
```

Coding agents automatically receive the template's always-on footgun notes (boot JDK,
`CC`/`CXX` for Fedora's `ccache` symlinks, and `isx-trust` / `VerifyCACerts`) plus three
on-demand skills from `Sanne/skills`: `openjdk-configure`, `openjdk-test`, and
`openjdk-contribute`.

### Reviewing with a read-only token

`tpl-isx-review` is for an agent that reviews a change and must not change GitHub. It pins a
GitHub account of its own, so the proxy hands its instances only that account's token. isx does
not check what a token may do, so the account's name is the promise: store a token there that can
only read.

Create a [fine-grained token](https://github.com/settings/personal-access-tokens/new) whose
repository access is "Public repositories", which can only read. To review private repositories,
select them instead and grant read-only Contents and Pull requests; such a token covers the
repositories of one owner.

Then store it with `isx account add github`. The first GitHub token isx gets is saved as the
account `default`, without asking for a name, and every template without a pin uses it. So if you
have no GitHub token in isx yet, run `isx account add github` once with your usual token first.
Run it again with the read-only token, choose `a` to add a second account, and name it
`readonly`.

Until that account exists, `isx build tpl-isx-review` stops with an error that names the missing
account, and so do `isx build --all`, `--missing`, `--out-of-sync` and `--with-descendants` when
they would build it: they check every template first and build none of them. The pin binds the
agent, not you: `isx account set <instance> github=<account>` still gives one instance another
account. Any template whose instances must not change GitHub can pin the same account in its
`accounts:`.

## Tools

| Tool | Description |
|------|-------------|
| `podman` | Podman with Docker socket compatibility, configured for Testcontainers |
| `gradle` | Gradle 9.9.0 (installed to `/opt`, symlinked to PATH) |
| `mx` | GraalVM's `mx` build tool (cloned to `/opt/mx`, `mx` on PATH) |
| `labsjdk` | JVMCI-enabled labsjdk fetched by `mx` into `/opt/jdks` and set as `JAVA_HOME` (param: `jdk_id`) |
| `jtreg` | JTReg test harness (`/opt/jtreg`, `JT_HOME` set, `jtreg` on PATH) |
| `gtest` | GoogleTest 1.14.0 source for HotSpot C++ unit tests (`/opt/gtest`, `GTEST_HOME` set) |
| `jmh` | Pinned JMH 1.37 JAR bundle for OpenJDK in-tree microbenchmarks (`/opt/jmh`, `JMH_HOME` set) |
| `skara` | Skara CLI (`git jcheck`, `git webrev`, `git pr`, `git defpath`, `git sync`) |
| `pinchtab` | [PinchTab](https://github.com/pinchtab/pinchtab) browser control for agents — headless Chromium, the `pinchtab` skill (params: `allowed_domains`, `mcp`) |
| `mise` | mise tool version manager (from the jdxcode/mise COPR, shims on PATH) |

### Giving an agent a browser

Add `pinchtab` to any template to put a real browser behind a token-efficient CLI:

```yaml
tools:
  - pinchtab
```

The agent gets the upstream `pinchtab` skill in the shared skills directory, so
it can open pages, read them as accessibility snapshots rather than raw HTML,
click through flows, and export screenshots or PDFs. Nothing needs to be
started first — `pinchtab nav <url>` launches the control-plane server on
demand. For a server that survives a container restart, run `pinchtab daemon
install` inside the container.

As with any isx skill, Claude Code picks it up automatically through the
`~/.claude/skills` symlink; other agents get a working `pinchtab` CLI but have
to be pointed at `~/.agents/skills/pinchtab/SKILL.md` themselves.

PinchTab ships locked down to locally hosted sites, which makes it useless for
an agent doing research, so this tool opens the allowlist (`allowed_domains`
defaults to `*`) on the isx premise that the container is the blast radius.
Everything else stays at PinchTab's recommended defaults — IDPI strict mode
enforcing, the content guard wrapping page text as untrusted, sensitive
endpoint families off — and `pinchtab security` inside the container reports
the allowlist as the single deviation.

Know what the open allowlist means here specifically. The host proxy injects
real credentials for intercepted domains, and a loaded page's *own JavaScript*
reaches them: a cross-origin `fetch('https://api.github.com/user')` from a
visited page comes back authenticated, because GitHub's API allows every
origin. That is exposure the agent never chose, and it is a property of putting
any browser in a credential-injecting container — not of PinchTab.

`allowed_domains` gates **navigation**, so narrowing it decides which pages get
to run JavaScript at all. It does not contain one that already did: a page
served from localhost still read the GitHub API with the allowlist set to
`localhost` alone. Narrow it to keep hostile pages out, not to declaw them:

```yaml
tools:
  - pinchtab: {allowed_domains: "quarkus.io,*.quarkus.io,github.com"}
```

(`*.quarkus.io` matches subdomains but not the apex, so list both.)

Set `mcp: true` to also register PinchTab's MCP server with Claude Code and
install the `pinchtab-mcp` skill; the default is the CLI path, which works for
any agent that can run a shell command.

## Contributing

To add a new template, create a YAML file in `images/` — see the [incus-spawn documentation](https://github.com/Sanne/incus-spawn) for the image definition format. Custom tools go in `tools/`.

### CI

Every pull request, and every push to `main`, runs `.github/workflows/ci.yml` with the latest isx release.

The `check definitions` job loads every template and tool through isx.
It fails when isx does not load exactly one definition from a file, warns about a file, or reports a finding on a template.
It also fails when a template lists a tool isx does not know, which `isx build` would skip with only a warning.

The `build` jobs then build the templates the change reaches on a real Incus, one job per template.
A changed template is built, and so is every template that lists a changed tool.
A changed tool that no template here lists is built alone, in a template `ci-tool-<tool>` on `tpl-dev`.
A change to the CI alone builds `tpl-tamboui`.
Building a template builds its parents, but not the templates that inherit from it.
Maven Central limits how often a runner's shared address may download, so the build's proxy fetches an artifact it lacks from Google's mirror of Central first.
The proxy still confirms each mirrored copy with Central when it is next used.
The proxy's Maven, Gradle and npm caches are kept between runs in the Actions cache, one per template, restored only by the same template.
Only runs on `main` save them, since a pull request can restore only its own caches and those of `main`.
So a push to `main` builds the templates it reached as well, to fill them.

`templates` is the one check to require: it fails when either job fails.
To build other templates, run the workflow by hand with their names, or `all`.
The repository variable `ISX_CI_VERSION` pins the isx release, such as `v0.5.2`; both jobs use the one the check resolved.
