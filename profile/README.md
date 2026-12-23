# Meshifact

Meshifact shares game builds between a team's own computers, so a small team does not have to pay
for a file server.

One person publishes a build. Teammates download it from any online computer that has a copy, and
their computers then share it too.

## What you can do

* Publish a folder or file under a permanent name and build ID, such as `game@1234`.
* Put a build on a branch such as `main` or `stable`. You can promote it to another branch, or roll
  back to an older build, without uploading it again.
* Add labels such as `win64`.
* Open a web page on your own computer that lists the team's builds and how many online computers
  have each one.
* Send a teammate a link that opens the build in their copy of Meshifact.

## How it works

### Joining

One computer is the team's **primary**. An admin sends an invite, and the new person chooses a
password. The primary then gives their computer a signed membership certificate.

Computers check each other's certificates without contacting the primary. If the primary goes
offline, members can still connect, publish and download until their certificates expire. A
certificate lasts 14 days by default, and Meshifact renews it daily while the primary is online.

### Transferring builds

Builds travel encrypted between members' computers. If home routers block a direct connection,
Meshifact tries to open one with WebRTC. If that also fails, the primary relays the encrypted data
and does not store it.

Meshifact splits files into 1 MiB chunks and names each chunk by its SHA-256 hash, in the content ID
format that IPFS uses. The receiving computer checks every chunk against its name. A file that
is the same in two builds is stored once.

Meshifact is written in TypeScript. It runs on Node.js and uses libp2p for connections.

## Repositories

| Repository | Contents |
| ---------- | -------- |
| `node`     | The program that runs on every computer, its web page and the Windows installer |
| `cli`      | The `meshifact` command |
| `links`    | The web page that opens shared build links |
| `skills`   | Instructions that coding agents use to test Meshifact |
| `client`   | Empty. Reserved for a desktop client |

Some of these repositories are private while we test.

## Project status

Meshifact has no public release yet. Everything described above is built, but we have not yet tested
connections between real home networks.

We plan to add:

* Admin computers that can sign people in when the primary is offline
* Removal of a person or device that takes effect on every computer immediately
* Authentik sign-in for admin changes
* CI accounts that can publish only to chosen branches
* Computers that automatically keep copies of new builds
* Import from S3 or a folder
* Automatic removal of old builds
* Linux packages
