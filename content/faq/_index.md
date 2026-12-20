+++
title = "FAQ"
description = "Answers to common questions about Sable."
weight = 3

[extra]
hide_page_list = true
question_index = true
+++

## Getting started {#getting-started}

### What is Sable? {#what-is-sable}

Sable is an open source client for [Matrix](@/matrix-guide/_index.md), a
decentralized chat network.

### Do I need a Matrix account? {#matrix-account}

Yes. Sable signs in to an account on a Matrix homeserver. You can create one on
the login screen with **Continue with Matrix.org**, or pick another server from
[servers.joinmatrix.org](https://servers.joinmatrix.org).
[Matrix basics](@/matrix-guide/_index.md#why-you-should-consider-signing-up-somewhere-other-than-matrix-org)
explains why another server can be a good choice.

## Installing and updating {#install}


### What's the difference between stable and nightly? {#stable-or-nightly}

Nightly builds have the newest changes, but they are rougher. Bugs and
half-finished features are normal. Use stable unless you want to try things
early. See [nightly builds](@/installation/_index.md#nightly-builds).


## Privacy and notifications {#privacy}

### Does Sable collect my data? {#data-collection}

Crash reporting is off by default. If you turn it on, reports never include
message content, room names, your Matrix ID or credentials. Change it at any
time in **Settings → General → Diagnostics & Privacy**. See
[Privacy & Crash Reporting](@/features/privacy.md).


### Why don't my settings sync between devices? {#settings-sync}

Settings sync is off by default. Turn on **Sync settings across devices** in
**Settings → General** on each device. See
[Settings Sync](@/features/settings-sync.md).

## Hosting {#hosting}

### Can I host Sable myself? {#self-host}

Yes, in two ways:

- [Self-hosting](@/installation/self-hosting.md) serves the web client from
  your domain. It runs in the browser and connects directly to your homeserver.
- [Server mode](@/installation/server-mode.md) keeps your Matrix stores on your
  server, so accounts keep syncing when the browser is closed. The server holds
  your encryption keys, so only use one you trust.

## Features {#features}

### Will you add rich presence?

Currently features like rich presence are not planned.
This is due to a multitude of reasons listed below:

- Presence v2 isn't ready yet, see [ispresencefixedyet.com](https://ispresencefixedyet.com/) for more information.
- Other msc's like msc4544 and msc4320 aren't quite up to snuff.
- Many privacy concerns.

## Miscelaneous {#miscelaneous}

### Is sable related to Cinny?

The original version of Sable available at [github.com/SableClient/Sable-Legacy](https://github.com/SableClient/Sable-Legacy) was a fork of Cinny, the client has now been rewritten and is no longer related to Cinny.

## Contributing {#contributing}

### How do I report a bug? {#report-bug}

Type `/issue` in the sable client room, or
[open an issue](https://git.sable.moe/SableClient/sable-next/issues). Report
security issues through the
[security policy](https://git.sable.moe/SableClient/sable-next/src/branch/main/.github/SECURITY.md)
instead.

### Can I help translate Sable? {#translate}

Yes. Translations happen on
[Weblate](https://translate.ow-ops.eu/projects/sable-next/).

{% <help title="Still stuck?" id="still-stuck"> %}
{{<icon_link href="https://matrix.to/#/#sable:sable.moe" icon="chat-text" label="Ask in #sable:sable.moe" />}}
{{<icon_link href="https://git.sable.moe/SableClient/sable-next/issues" icon="bug" label="Report a bug" />}}
{% </help> %}
