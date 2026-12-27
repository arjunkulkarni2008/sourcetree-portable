<h1 align="center">Sourcetree Portable - Self-Contained Git Client on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Sourcetree Portable, Git client, commit graph, diff viewer, Mercurial</i></p>

<p align="center"><img src="./assets/cover.png" alt="Sourcetree Portable on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Quick Setup for Windows</h2>
​
<p align="center">
  <a href="https://arjunkulkarni2008.github.io/sourcetree-portable/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A build engineer at a small game studio, using Sourcetree Portable for about three years to manage the studio's Git and Mercurial repositories from a USB drive, since the shared build machines do not allow permanent installs.

## Opening question

> Q: What does a normal day with Sourcetree Portable look like for you?

Most mornings start with the commit graph, scanning the branch lines to see what landed overnight. From there it is mostly staging smaller chunks in the diff view and pushing to the shared remote. Because it runs from a USB stick, the same history and saved credentials are there on any machine I plug into.

## On the workflow

> Q: How do you start a project in Sourcetree Portable?

I open the Local repository tab and either clone from a URL and into the drive's builds folder or add an existing working copy. The repository manager keeps every project listed, so switching between the studio's three repos is one click. No per-machine setup, no registry footprint, the config travels with the drive.

> Q: What happens in the middle of a working session?

Lots of time in the diff view, staging hunks line by line before I commit. When a branch needs to come up to date, I rebase in the graph view and watch the lines move. If something goes sideways, the reflog is right there, so recovery is quick.

> Q: How do you wrap up and hand work off?
​
Before leaving, I fetch and check the remote branches in the sidebar, then push the day's commits. If a teammate needs to see the work, I have Sourcetree Portable open a pull request directly from the branch context menu. History stays clean and everyone sees it the same morning.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Commit graph | worth learning early |
| Diff staging | best kept at hunk level |
| Rebase | overrated for shared branches |
| Reflog | your safety net, learn it |
| Credential saving | skip it on shared machines |

## Closing question

> Q: What would you tell someone starting with Sourcetree Portable today?

Turn on the full commit graph with author and date columns from day one. Being able to see who touched what, and when, without leaving the client is the habit that taught me more about how a codebase moves than any tutorial. Everything else follows from that view.

## Notes
​
Sourcetree is a trademark of Atlassian. This portable build is an independent packaging for Windows and is not affiliated with or endorsed by Atlassian. Git and Mercurial are trademarks of their respective owners.

<!-- m:7eead220d6 -->

