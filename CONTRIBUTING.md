# MyFirstHomelab.com - Guiding Principles

## Mission

Get a brand-new user from "old PC in a closet" to a small, working,
recoverable homelab - as simply as possible. Nothing else.

The reader is a beginner with limited technical experience. They are nervous
about breaking things. The site's job is to remove choices, remove fear, and
deliver a working result fast to build confidence.

## How to Contribute

This guide is community-maintained and meant to stay accurate as Proxmox,
Debian, Docker, and the featured apps evolve. Contributions that keep the
path working and easy to follow are always welcome:

- **Found a mistake or something out of date?** An unclear step, a changed
  UI label, a stale link, or a command that no longer matches its upstream
  docs: [open an issue](https://github.com/Backroads4Me/my-first-homelab/issues),
  or send a pull request directly.
- **Verified a step on current releases?** Pull requests that confirm or
  update exact UI labels, image tags, and commands against fresh installs help
  keep the guide trustworthy.
- **Disagree with a choice?** Open an issue and make the case. The path is
  opinionated, but its decisions are open to discussion. The
  [Why This Path](https://myfirsthomelab.com/reference/why-this-path/) page
  explains the current reasoning. Suggestions that make the one path simpler,
  clearer, or more reliable are welcome. Suggestions that add a second way to
  do a step, or widen the scope, usually are not.
- **Want to add something?** Open an issue to discuss it before writing it.
  See Scope Boundaries below.

Before opening a pull request:

1. Read the Writing Rules and Technical Conventions below. They govern what
   goes on the pages, not what can be discussed.
2. Run `npm install`, then `npm run dev` to preview your change locally.
3. Run `npm test` (type check and full build) and make sure it passes.
4. Write each paragraph of a guide page on a single line. The repository's `.markdownlint.jsonc`
   holds the lint settings, which a markdownlint editor extension picks up.

## The One Path

The site teaches exactly one opinionated path:

1. Set up VS Code with Remote-SSH on the reader's everyday computer, and create
   the SSH key the LXC will use
2. Install Proxmox VE on an old PC (direct install, no alternatives)
3. Create one unprivileged Debian LXC, injecting that SSH key
4. Connect VS Code to the LXC over SSH and update Debian
5. Install Docker + Compose in the LXC; snapshot (`docker-clean`)
6. Install Dockhand via a Compose file
7. Deploy Heimdall through the Dockhand UI; snapshot (`working-dashboard`)
8. Add Beszel and Dozzle through Dockhand; snapshot (`monitoring-installed`)
9. Connect remotely: create a Tailscale account, install TSDProxy through
   Dockhand, and reach every app over the tailnet with HTTPS; snapshot
   (`remote-access`). Point readers to Tailscale's own install guides for
   the computer and phone apps instead of re-writing them.
10. **Perform a rollback**: delete the dashboard, roll back the snapshot,
    clone the LXC. Proving that a mistake is cheap to undo is the
    emotional core of the site.

### The LXC decision

Proxmox's documentation prefers a VM for Docker, and the site says so in one
honest sentence. The site still uses an LXC, 100%, because of snapshots. Instant
rollback and cloning are what give a beginner confidence on modest hardware
and make it easy to fix a mistake.

### Opinionated by design (say it, own it)

The path is deliberately opinionated for simplicity and speed. Readers are
fully expected to outgrow it. That is the guide working as intended. The
Start Here page says this in one sentence. The Why This Path page holds the
full explanation and the trade-offs behind each choice; when a choice in the
guide changes, update that page too.

## Writing Rules

1. **One path, no alternatives.** Never present Option A/Option B. If a
   choice exists, this site has already made it.
2. **No caveats** unless ignoring one breaks the very next step. No "on older
   releases…", "advanced users might…", "in production you would…".
3. **Task-shaped pages.** One page = one sitting. Every page ends with
   something working and a link to the next page. Starlight's Next link,
   driven by `sidebar.order`, provides that link; do not add a second one in
   the text.
4. **Short.** Pages stay under ~150 lines of markdown. If it grows past
   that, try to cut; do not split into more pages.
5. **Consistent voice.** Write in neutral second-person instructions ("you",
   "this guide") so pages from different contributors read as one cohesive
   guide. Avoid conversational filler like "let's" or "we're going to".
6. **UI over shell** wherever the Proxmox web interface can do the job
   (updates, repositories, snapshots, clones). The shell appears only inside
   the VS Code integrated terminal, which the guide sets up early.
7. **Nothing intimidating above the fold.** No code blocks, ASCII diagrams,
   or jargon walls before the reader has been eased in. Prose first.
8. **Every command verified** against current official upstream docs before
   it lands on a page. Never trust an old page, a search summary, or memory
   for exact commands, image names, ports, or UI labels.
9. **Funnel, don't scatter.** The homepage sends everyone to Start Here and
   the site intends for every user to follow the same path. Deep links into
   the middle of the path are for cross-references inside the guide only.

## Technical Conventions

- `docker compose` (v2), never `docker-compose`. Compose files are named
  `compose.yaml`.
- Chosen stack: Dockhand (management UI, port 3000), Heimdall (dashboard,
  port 80), Beszel (monitoring, 8090), Dozzle (logs, 8080), TSDProxy
  (`almeidapaulopt/tsdproxy:2`, remote access over Tailscale, no published
  port).
- Every app's Compose file carries the label `tsdproxy.enable: "true"` from
  the page that introduces it. Earlier pages say the Connect Remotely page
  explains it.
- No unattended updates: back up, read release notes, update deliberately.
- Management interfaces stay on the home network and the reader's private
  tailnet. Never expose a port to the internet: no router port forwarding,
  no Tailscale Funnel, no public tunnels.

## Scope Boundaries

In scope: the one path above, plus slim reference pages (troubleshooting
keyed to this path's exact steps, a trimmed glossary, next steps, further
reading).

Phase 2: additions that pick up where the ten tasks end are welcome. That
means a few more pieces for the reader to build, such as additional apps,
and links for the Further Reading page. Phase 2 material sits after the
path, assumes the reader has finished it, and follows the same writing
rules. It never adds a second way to do a step in the path. Open an issue to
propose a Phase 2 piece before writing it.

Out of scope: VMs, Proxmox Backup Server, public exposure (port forwarding,
Tailscale Funnel, Cloudflare tunnels), reverse proxies and certificates for
home addresses, VLANs, clustering.
