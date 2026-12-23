# Meshifact

Meshifact lets small game teams share builds directly between their own computers, without paying
for a file server.

Someone publishes a build, teammates download it from whoever already has it, and every download
adds another copy to download from.

## What it does

* **Publish and pull builds.** A build is a folder or file with a permanent name and build ID, such
  as `game@1234`.
* **Organise them.** Put builds on branches such as `main` and `stable`, promote or roll back
  without uploading again, and add labels such as `win64`.
* **See what is available.** Every computer serves a page listing the team's builds and how many
  peers have each one.
* **Share a link.** Teammates open the build in their own copy of Meshifact.
* **Keep working through an outage.** Members can still connect, publish and pull while the primary
  server is down, until their membership is due for renewal (14 days by default).

## How it works

### Joining
One computer is the team's **primary**. It invites people, signs them in, and gives each device a
signed membership certificate. Devices check each other's certificates themselves, so only members
can join and the primary does not have to be online.

### Moving data
Builds travel directly between members' computers, encrypted. When both sides are behind home
routers, Meshifact tries to open a direct path between them. If that fails, the primary relays the
encrypted traffic without storing it.

### Checking data
Files are split into chunks named by their content, using IPFS-style content identifiers. Every
chunk is verified on arrival, and identical files are stored only once.

## Technology

* TypeScript and Node.js
* libp2p
* IPFS-style content addressing

## Repositories

| Repository | Purpose |
| ---------- | ------- |
| `node`     | Runs on every computer: storage, peer connections, sign-in, web page and Windows installer |
| `cli`      | The `meshifact` command |
| `links`    | Static page that opens shared build links |
| `skills`   | Agent skills for working on Meshifact |
| `client`   | Desktop client (planned) |

Some repositories are still private while the project is being tested.

## Project status

Meshifact is in early development and has no public release yet.

**Working:** invites and password sign-in, publishing and pulling, branches and labels, web page,
share links, relaying, Windows installer and update checks.

**Planned:**

* Extra admin machines that can stand in for the primary
* Immediate removal of people and devices across the network
* Authentik sign-in for admin changes
* Restricted CI accounts, always-on mirrors, and import from S3 or a folder
* Automatic clean-up of old builds
* Linux packages
