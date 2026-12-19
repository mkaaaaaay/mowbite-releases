<p align="center">
  <img src="docs/logo.svg" alt="MowBite logo" width="96">
</p>

<h1 align="center">mowbite-releases</h1>

<p align="center">
  The signed release files of MowBite OS.<br>
  Mowers and the installer fetch them from here and check every one.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/channel-preview-d4ac4a" alt="Channel: preview">
  <img src="https://img.shields.io/badge/signed-Ed25519-4cbf72" alt="Signed with Ed25519">
  <a href="#licenses"><img src="https://img.shields.io/badge/license-per%20component-5b9df0" alt="License: per component"></a>
  <a href="https://discord.gg/VpPFRx9Ce4"><img src="https://img.shields.io/badge/Discord-MowBite-5865f2?logo=discord&logoColor=white" alt="MowBite Discord"></a>
</p>

<p align="center">
  <a href="#what-is-here"><b>What is here</b></a> ·
  <a href="#the-index"><b>The index</b></a> ·
  <a href="#check-a-file-yourself"><b>Check a file</b></a> ·
  <a href="#licenses"><b>Licenses</b></a> ·
  <a href="https://discord.gg/VpPFRx9Ce4"><b>Discord</b></a>
</p>

![The signed index lists the releases, the mower and the installer fetch from them](docs/layout.svg)

This repository holds no source code. Its [releases](https://github.com/mkaaaaaay/mowbite-releases/releases) are the
files a mower with [MowBite OS](https://github.com/mkaaaaaay/mowbite-os) installs: the OS, its updater, the app, the
planner and the base system for a new mower.

You do not download anything here by hand. The
[MowBite OS installer](https://github.com/mkaaaaaay/airseekers-tron-installer) fetches what a new mower needs, and a
mower that runs MowBite OS looks here for updates by itself. Both check the signature of every file before they use it.

> [!NOTE]
> **Preview.** So far every release here is a preview. MowBite OS is at an early stage and things still change.

MowBite is a community project and not affiliated with Airseekers or YardForce. Questions, test reports and news:
the [MowBite Discord](https://discord.gg/VpPFRx9Ce4).

## Contents

- [What is here](#what-is-here)
- [Who reads it](#who-reads-it)
- [The index](#the-index)
- [Channels](#channels)
- [Check a file yourself](#check-a-file-yourself)
- [The MowBite project](#the-mowbite-project)
- [Licenses](#licenses)

## What is here

Each release holds one part in one version. A bundle is a `.tar.gz` with its signature in a `.sig` file beside it.

| Release | What | Files |
| --- | --- | --- |
| `index` | the signed list of all bundles, see [The index](#the-index) | `index.json` |
| `os-<revision>` | [MowBite OS](https://github.com/mkaaaaaay/mowbite-os) | `mowbite-os-<revision>.tar.gz` |
| `host-<revision>` | mowbite-host, the updater beside the OS | `mowbite-host-<revision>.tar.gz` |
| `app-<revision>` | the [MowBite app](https://github.com/mkaaaaaay/mowbite) as the mower serves it | `mowbite-app-<revision>.tar.gz` |
| `planner-<revision>` | the [MowBite Planner](https://github.com/mkaaaaaay/mowbite-planner) | `mowbite-planner-<revision>.tar.gz` |
| `tron-base-<number>` | the base system the installer writes on an Airseekers Tron | `base.json`, `installer-base-<number>.img.zst`, `tables.json`, a loader |

`<revision>` is the start of the commit a bundle was built from. The OS and mowbite-host come from the same
repository.

A `tron-base` release is for the installer only. `base.json` names the image with its size and sha256, `tables.json`
holds what the installer accepts on a mower before it writes, and the loader is the one of the chip's vendor that
the installer uses to reach the flash over USB. `base.json`, `tables.json` and the loader are signed like the bundles.

## Who reads it

- **The mower.** mowbite-host looks at the index every 6 hours and when you ask in the app. It picks the newest
  bundle of each part in its channel, downloads it and checks size, sha256 and signature. Installing is your tap in
  the app, or automatic at night if you switch that on. How an update goes on from there is in
  [Updates](https://github.com/mkaaaaaay/mowbite-os#updates) of MowBite OS.
- **The installer.** It picks the newest OS for the mower, the planner and the app this OS names, and the base
  system that fits. The mower then installs them on its first start, without the internet.

A mower can also be updated without the internet: a bundle can be put into the inbox folder on the mower.

## The index

`index.json` in the release `index` lists every bundle. `index.json.sig` is its signature.

```json
{
  "schema": 1,
  "serial": 1795722849,
  "date": 1795722849,
  "bundles": [
    {
      "component": "os",
      "revision": "15a410116201",
      "serial": 1795712001,
      "date": 1795721976,
      "size": 78288829,
      "sha256": "a3e6c76f53622d84aa68ed437259361c2d676f21b3b6fa2f91de78fd15d07a27",
      "file": "mowbite-os-15a410116201.tar.gz",
      "url": "os-15a410116201/mowbite-os-15a410116201.tar.gz",
      "release": "os-15a410116201",
      "channel": "preview",
      "min_app": "1.4.0-beta.20",
      "api": 71,
      "api_break": 1,
      "platforms": ["tron"]
    }
  ]
}
```

- The **serial** of the index only goes up. A mower refuses an index that is older than the last one it saw.
- Every bundle has a **serial** of its own. A mower only takes a bundle that is newer than what it has.
- The index only chooses. After the download every file is checked against its own signature.
- `url` is the release and the file below `https://github.com/mkaaaaaay/mowbite-releases/releases/download/`.

<details>
<summary><b>The fields of a bundle</b></summary>

| Field | What |
| --- | --- |
| `component` | `os`, `host`, `app`, `planner` or `tron-base` |
| `revision` | the start of the commit it was built from, for `tron-base` its number |
| `serial` | what makes one bundle newer than another |
| `date` | when it was made, in seconds since 1970 |
| `size`, `sha256` | of the file |
| `file`, `release`, `url` | the name of the file, its release and both as a path |
| `channel` | `stable` or `preview` |
| `platforms` | `os`: the mowers this bundle is for |
| `api`, `api_break` | `os`: the numbers of the app interface it speaks |
| `min_app` | `os`: the oldest app it works with |
| `version`, `api` | `app`: its version and the range of the app interface it works with |
| `version`, `interface`, `files_version` | `planner`: its version and the numbers of its interface and its files |
| `base` | `tron-base`: its level, an OS bundle names the lowest one it needs |

</details>

## Channels

There are two channels, `stable` and `preview`. A mower on `stable` (the default) only takes stable bundles, a mower
on `preview` takes both. So far every release is a preview, and GitHub shows them as pre-releases.

## Check a file yourself

The signatures are SSH signatures, so `ssh-keygen` of OpenSSH checks them. The public keys are in MowBite OS and in
the installer. Each kind of file has a namespace of its own, so a signature for one kind does not hold for another.

```bash
curl -LO https://raw.githubusercontent.com/mkaaaaaay/mowbite-os/main/platform/tron/rootfs/files/etc/mowbite/allowed_signers
curl -LO https://github.com/mkaaaaaay/mowbite-releases/releases/download/index/index.json
curl -LO https://github.com/mkaaaaaay/mowbite-releases/releases/download/index/index.json.sig
ssh-keygen -Y verify -f allowed_signers -I mowbite -n mowbite-index -s index.json.sig < index.json
```

It answers `Good "mowbite-index" signature for mowbite ...`. A bundle works the same way with its own namespace:

```bash
ssh-keygen -Y verify -f allowed_signers -I mowbite -n mowbite-os \
  -s mowbite-os-<revision>.tar.gz.sig < mowbite-os-<revision>.tar.gz
```

| File | Namespace | Keys |
| --- | --- | --- |
| `index.json` | `mowbite-index` | MowBite OS and installer |
| `mowbite-os-*.tar.gz` | `mowbite-os` | MowBite OS and installer |
| `mowbite-host-*.tar.gz` | `mowbite-host` | MowBite OS |
| `mowbite-app-*.tar.gz` | `mowbite-app` | MowBite OS and installer |
| `mowbite-planner-*.tar.gz` | `mowbite-planner` | MowBite OS and installer |
| `base.json` | `mowbite-base` | installer |
| `tables.json` and the loader | `mowbite-tables` | installer |

The keys of MowBite OS are in
[allowed_signers](https://github.com/mkaaaaaay/mowbite-os/blob/main/platform/tron/rootfs/files/etc/mowbite/allowed_signers)
of its root file system, the keys of the installer in
[keys/allowed_signers](https://github.com/mkaaaaaay/airseekers-tron-installer/blob/main/keys/allowed_signers).

## The MowBite project

- [MowBite OS on mowbite.com](https://mowbite.com/mowbite-os/): what it does, setup and safety checks, with
  pictures from the app.
- [MowBite](https://github.com/mkaaaaaay/mowbite): the app on the mower, with live dashboard, map editor, recording
  areas by driving, schedule and history. Also on
  [Google Play](https://play.google.com/store/apps/details?id=io.github.mkaaaaaay.mowbite).
- [MowBite OS](https://github.com/mkaaaaaay/mowbite-os): the software that runs the mower: positioning, mowing,
  docking and updates.
- [MowBite OS installer](https://github.com/mkaaaaaay/airseekers-tron-installer): puts MowBite OS on an Airseekers
  Tron over USB and takes it back to the vendor system.
- [MowBite Planner](https://github.com/mkaaaaaay/mowbite-planner): the mowing planner, it keeps the whole mower away
  from edges and obstacles, not just its middle.
- [MowBite for Home Assistant](https://github.com/mkaaaaaay/mowbite-ha): Home Assistant integration for OpenMower
  mowers, with the MowBite card and map.
- [MowBite Updater](https://github.com/mkaaaaaay/mowbite-updater): keeps OpenMower, MowBite and the planner up to
  date on OpenMower mowers.
- [MowBite Discord](https://discord.gg/VpPFRx9Ce4): questions, test reports and news.

## Licenses

Each component has its own license:

- the files of this repository and the bundles of mowbite-os and mowbite-host: GNU Affero General Public License
  v3.0 (AGPL-3.0-only, [LICENSE](LICENSE) in this repository), bundles published earlier under PolyForm Strict as well
- app: AGPL-3.0-only from app-63b65b6f1521 on, PolyForm Noncommercial 1.0.0 in the bundles before
- planner: PolyForm Noncommercial 1.0.0 in the bundles published so far

For terms other than these a separate license is available from the licensor, for contact see the profile of
[mkaaaaaay](https://github.com/mkaaaaaay). Everything here comes without any warranty.

Bundles also bring programs of others under their own licenses. They are named in
[License](https://github.com/mkaaaaaay/mowbite-os#license) of MowBite OS.
