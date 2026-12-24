<h1 align="center">Meshifact</h1>

<p align="center">Peer-to-peer distribution of game builds for small teams.</p>

<p align="center">
  <a href="https://github.com/Meshifact/releases/releases/latest">Download</a> •
  <a href="#features">Features</a> •
  <a href="#artifact-lifecycle">Lifecycle</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#getting-started">Getting started</a> •
  <a href="#architecture">Architecture</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Meshifact/.github/main/profile/images/projects.png" width="830" alt="The Projects page. Two projects, lantern-hollow and level-editor, list the newest artifact on each branch, the number of copies online, and a Launch or Download button.">
  <br>
  <em>The newest artifact on each branch, with the number of copies online.</em>
</p>

## Overview

Meshifact shares game builds between the computers of a small team. One person publishes a folder or
file as an **artifact**. Teammates download it from any online computer that has a copy, and their
computers then share it too. It consists of a Windows desktop app and the `meshifact` command-line
tool.

## Features

| Feature | Description |
| ------- | ----------- |
| Permanent artifacts | Each artifact has a name and an ID, such as `game@1234`. Its files never change. |
| Branches | Place artifacts on branches such as `main` and `stable`. Promote or roll back with the command line, without uploading again. Admins control who may publish. |
| Subscriptions | A subscribed computer downloads each new artifact of a project on a branch and keeps as many as you choose. |
| Launch options | Start a downloaded program from the app, with parameters set by the publisher. |
| Tray panel | Pin up to five branches to download or launch from the Windows tray. |
| Share links | A link opens the artifact in a teammate's app. It grants no access to people outside the team. |
| Notes and labels | Describe an artifact and tag it, for example with `win64`. |
| Command line | Publish and download from scripts. |

## Artifact lifecycle

```mermaid
flowchart TD
    publish([Publish a folder or file])
    branch["Current artifact<br>on a branch, such as<br>main or stable"]
    none[Artifact on no branch]
    subscriber["A subscribed computer<br>downloads it automatically"]
    teammate[A teammate downloads it]
    share[Computers with a copy share it]
    publish -->|to a branch| branch
    publish -->|without a branch| none
    none -->|promote| branch
    branch --> subscriber
    branch --> teammate
    none --> teammate
    subscriber --> share
    teammate --> share
```

The publisher's computer shares the artifact from the start. Publishing without a branch is open to
every member, and teammates can download the artifact with its link. Publishing or promoting to a
branch requires permission for that branch. Admins always have it and can give it to other members.

An artifact can be promoted to any branch and stays on the branches it was already on. Each project has its own current artifact on a branch: the one
placed there most recently. To roll back, promote an older artifact to
the branch again.

The publisher or an admin can delete an artifact permanently. Each computer removes its stored copy
when it learns of the deletion. Folders that downloads have already written are not removed. If the
deleted artifact was current on a branch, the same project's artifact placed there before it
becomes current again,
and subscribed computers update their branch folder to it.

Promoting, rolling back and deleting are done with the `meshifact` command, not in the app.

## Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/Meshifact/.github/main/profile/images/detail.png" width="830" alt="The page for lantern-hollow 0.8.0, with its launch options, notes, branch, size and the computers that have a copy.">
  <br>
  <em>Artifact details and the computers that hold a copy.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Meshifact/.github/main/profile/images/people.png" width="830" alt="The People window, listing members with their roles and status, including one pending invite.">
  <br>
  <em>Member invitations and roles.</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Meshifact/.github/main/profile/images/panel.png" width="340" alt="The tray panel, showing the connection status, three pinned branches and menu commands.">
  <br>
  <em>Pinned branches in the tray panel.</em>
</p>

## Installation

Download the installer from the
[latest release](https://github.com/Meshifact/releases/releases/latest) and run it.

* Requires 64-bit Windows. The app installs for the current user and needs no administrator rights.
* The installer is not code-signed, so Windows may warn that the publisher is unknown.
* If Windows Firewall asks, allow access so that teammates can connect directly.
* The app installs only updates that are signed with the Meshifact release key.

## Getting started

1. On the first computer, choose **Start a network**. This computer becomes the team's **primary**.
2. In **People**, create an invite for each teammate and send it privately.
3. Each teammate installs Meshifact, chooses **Join**, pastes the invite and sets a password.
4. Choose **Publish** and select a folder or file.

The app also installs the `meshifact` command:

```bash
meshifact publish ./Build --name game --build-id 1234 --branch main
meshifact pull game@1234
meshifact promote game@1234 stable
```

By default, only admins can publish or promote to `main` and `stable`.

## Architecture

### Membership

The primary signs a membership certificate for each computer. Computers verify each other's
certificates without contacting the primary. A certificate lasts 14 days by default and is renewed
daily while the primary is online.

If the primary is offline, members can still connect, publish and download until their certificates
expire. Computers that can reach each other only through the primary lose that connection. New invites
and sign-ins also need the primary.

### Transfer

* Files are split into 1 MiB chunks, each identified by its SHA-256 hash in the content ID format that
  IPFS uses.
* A computer downloads from several peers at once, verifies every chunk and can resume an interrupted
  download.
* Identical chunks are stored once, so unchanged files take no extra space across artifacts.

### Connectivity

Traffic between members is encrypted. Meshifact tries the following paths in order.

1. A direct connection.
2. WebRTC hole punching. Public STUN servers from Cloudflare and Google tell each computer its public
   address.
3. A relay through the primary, which passes on the encrypted data without storing it.

The primary should be reachable from the internet on TCP port 4311. Meshifact asks the router to open
the port with UPnP. If the router does not, forward the port manually.

Meshifact is written in TypeScript. It runs on Node.js and uses libp2p for networking.

## Repositories

| Repository | Contents |
| ---------- | -------- |
| [`releases`](https://github.com/Meshifact/releases) | Installers and release notes |
| [`links`](https://github.com/Meshifact/links) | The web page that opens share links |

The source code of the desktop app, the node and the command-line tool is not public.
