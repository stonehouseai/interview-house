# Interview House

This repository holds the installers of the Interview House desktop app, for macOS and Windows. It holds no source code.

[Interview House](https://interview.stonehouseai.com) is a service for online interviews. A candidate joins an interview in their browser, or with this app when the interviewer has chosen the app for that interview.

**Most interviews need nothing installed.** Your invitation says how you join. If it says "in your browser", you do not need this app: open your link in Chrome or Edge on a computer.

## Download

The simplest way is your invitation link. Open it on the computer you will use: its page has the download for that computer.

You can also take the newest version from [Releases](../../releases/latest):

| Your computer | File |
|---|---|
| Mac with Apple silicon | `InterviewHouse-<version>-arm64.dmg` |
| Mac with an Intel processor | `InterviewHouse-<version>-x64.dmg` |
| Windows | `InterviewHouse-Setup-<version>.exe` |

Not sure which Mac you have? Open the Apple menu and choose About This Mac. "Chip: Apple M…" means Apple silicon. "Processor: Intel" means Intel.

The other files of a release (`.zip`, `latest-….json`) are what an installed app uses to update itself. You do not need them.

A release marked "Pre-release" is for our own testing. Do not install it for an interview.

## What you need

- A Mac with macOS 12.3 or later, or a computer with Windows 10 or later. There is no app for a phone, a tablet or Linux.
- A camera and a microphone.

## Install

**Mac.** Open the downloaded file and drag Interview House to your Applications folder.

**Windows.** Open the downloaded setup file and follow it. If Windows shows "Windows protected your PC", choose "More info", then "Run anyway". Windows shows this because the installer is not signed yet.

Then open the app, sign in with the email address your invitation was sent to, and choose your interview. [Help for candidates](https://interview.stonehouseai.com/support/candidates) has every step.

## Check your download

A release here cannot be changed after it is published. If you have GitHub's command-line tool, you can check that a file you downloaded is the one we published:

```
gh release verify-asset <tag> <the file you downloaded> --repo stonehouseai/interview-house
```

`<tag>` is the release's name, for example `v2.0.0`.

## Updates

The app looks for a new version when it opens, and offers to download and install it.

## What the app does

During an interview the app can report applications that hide a window from screen sharing, and it tells your interviewer which displays and cameras are connected. Your interviewer can keep pictures of the screen you share. What applies depends on what your interviewer has chosen. Nothing is collected before you join, and the app shows you the full list first, for you to agree to.

See the [privacy policy](https://interview.stonehouseai.com/privacy) and the [terms of service](https://interview.stonehouseai.com/terms).

## Remove the app

**Mac.** Drag Interview House from your Applications folder to the Trash.

**Windows.** Open Settings, then Apps, find Interview House and choose Uninstall.

## Help

- [Help for candidates](https://interview.stonehouseai.com/support/candidates)
- Email: support@stonehouseai.com
- About the interview itself, such as its time or its result, ask your interviewer.

© Stonehouse Studio LLC
