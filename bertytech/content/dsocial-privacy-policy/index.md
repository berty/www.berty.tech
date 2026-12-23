---
title: "dSocial Privacy Policy"
type: fakepost
---

# dSocial Application

Last updated: December 23, 2026

## Foreword

dSocial is a decentralized social network published by the NGO Berty Technologies. Posts, replies, reposts, gnods
(likes), follows and profiles are stored on [gno.land](https://gno.land), a public blockchain.

This privacy policy covers the dSocial application for iOS and Android, as distributed by Berty Technologies on the
App Store and Google Play. It does not cover the Gnokey wallet (see the
[Gnokey privacy policy](https://berty.tech/gnokey-privacy-policy)), other gno.land applications, or builds of the
app made by third parties.

dSocial has no account, email address, phone number or password of its own, no advertising, no analytics and no
crash reporting. You can browse as a guest, try the demo mode, or sign in with a gno.land account through the Gnokey
wallet.

The application is under active development. When what it collects changes, this policy is updated and the date
above changes.

## Glossary

### gno.land

**gno.land** is a public blockchain. Everything written to it (transactions, addresses, call arguments, the text of
posts) is public, can be read by anyone, and cannot be deleted. The application reaches it through an RPC node; the
builds distributed on the stores use the Onyx test network (onyx-1) and its RPC node run by gno.land.

### Gnokey

**Gnokey** is the gno.land wallet, a separate application. dSocial never holds your account's keys: each action
you take (posting, following, reporting...) is a transaction that dSocial asks Gnokey to sign, and that you approve
there.

### dSocial services

The **dSocial indexer** reads the public gno.land blockchain and serves feeds, threads and notifications of replies
to the application. The **dSocial notification service** sends you a push notification when someone replies to
you. Both are run by Berty Technologies, on a server in the European Union.

## Data kept only on your device

- Settings: the network, whether to show posts from dSocial, whether you turned notifications on.
- If notifications are on: your gno.land address and the device's push token, to stop the notifications when you
  sign out.
- A short-lived value that matches Gnokey's answer to the request it belongs to.
- Whether the demo mode was offered and which version of the terms of use you dismissed.

Uninstalling the application, or clearing its data, deletes all of this.

In demo mode, everything happens on your phone: nothing is sent and nothing is kept when you leave it.

## Data sent by the application

| Data | To | When | Why |
|---|---|---|---|
| Queries for posts, threads, profiles and accounts, which can include your gno.land address | the RPC node and the dSocial indexer | while the app is open | show feeds, threads and profiles |
| A request to sign a transaction: the action, its arguments (such as the text of a post), your address | Gnokey, on your phone | when you act | Gnokey signs it and sends it to the gno.land network |
| Your gno.land address and the device's push token | the dSocial notification service | when you turn notifications on, and when you turn them off or sign out | notify you of replies |
| The text of a reply to you, and the addresses and identifiers of its thread | the Expo push service, then Apple or Google | when someone replies to you, if notifications are on | deliver the notification |
| A report, with the link to the post or account, its reason and your comment | Berty Technologies, by email from your mail app | when you report something as a guest | moderation |

As with any internet connection, the RPC node and the dSocial services see your IP address. The dSocial services
keep no record of the requests they receive.

## What is public on gno.land

The following are transactions, signed by your account through Gnokey: they are **public and permanent**, linked to
your gno.land address, and can be read by anyone on the blockchain, whether or not the application shows them.

- your posts, replies and reposts, gnods, follows and unfollows;
- your avatar (a small picture made on your phone from the photo you pick);
- your acceptance of the terms of use;
- the accounts you block and unblock, the words you mute and unmute;
- your reports of posts or accounts, with their reason and comment.

Moderation acts (a hidden post or account, a ban, a dismissed report, and their reason) are public too. A post
hidden by moderation is no longer shown in the application, but it stays readable on the blockchain. The terms of
use, which the application shows before your first action, give the rules.

## Who receives your data

- **The operator of the RPC node** receives your queries, under its own terms.
- **The gno.land network**: a transaction is public and permanent. Neither Berty Technologies nor anyone else can
  change or delete it.
- **Berty Technologies**, as the operator of the dSocial services, receives your queries to the indexer and, if
  you turn notifications on, your address and push token. As the moderator of dSocial, it reads reports, which are
  public on the blockchain, and the reports sent by email.
- **Expo**, Apple and Google deliver push notifications. Expo processes them under its own
  [privacy policy](https://expo.dev/privacy).

Berty Technologies does not sell your data or share it with anyone.

## How long data is kept

- The application keeps its data on your device until you uninstall it or clear its data.
- The notification service keeps your address and push token until you turn notifications off, sign out, or
  uninstall the application (Expo then reports the token as no longer valid).
- The dSocial services' logs, which can hold an address or a push token when an error occurs, are overwritten as
  they fill, at most 30 MB per service.
- Reports sent by email are kept as long as needed to handle them.
- Data written to the gno.land blockchain stays there for good.

## Security

All traffic between the application, the default RPC node and the dSocial services uses HTTPS. The application
never sees your account's private key: Gnokey signs every transaction, after you approve it.

## Permissions and device features

The application uses the internet connection. To set an avatar it opens the system photo picker, which gives it
only the photo you pick; the picture is resized on your phone and its metadata removed before it is published. It
asks for permission to show notifications only if you turn them on. It does not use the camera, the microphone,
your contacts, your location or any advertising identifier.

## Deleting your data

In the application you can turn notifications off and sign out; this removes your address and push token from the
notification service. Uninstalling the application deletes what it keeps on the device. For anything else held by
Berty Technologies, write to us (contacts below). Data written to the gno.land blockchain cannot be deleted by
anyone.

## Children

The application is not directed at children. How dSocial fights child sexual abuse and exploitation is described in
the [dSocial child safety standards](https://berty.tech/dsocial-child-safety-standards).

## Contacts

If you want to reach us, or you have questions about this privacy policy, please get in touch with us at:

- Email: hello@berty.tech
- Postal mail: Berty Technologies, 96 Boulevard Bessières, 75017 Paris, FRANCE
