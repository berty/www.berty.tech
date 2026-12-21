---
title: "Gnokey Privacy Policy"
type: fakepost
---

# Gnokey Application

Last updated: December 21, 2026

## Foreword

Gnokey (Gnokey Mobile) is a wallet for [gno.land](https://gno.land), a public blockchain, published by the NGO
Berty Technologies. It signs gno.land transactions with a session key kept on your phone, which your gno.land
account authorises from your computer with limits you choose.

This privacy policy covers the Gnokey application for iOS and Android, as distributed by Berty Technologies on the
App Store and Google Play. It does not cover gnokey or gnokey-pair on your computer, the web applications that
send requests to Gnokey, other gno.land applications, or builds of the app made by third parties.

Gnokey has no account, email address, phone number or password, no advertising, no analytics and no crash
reporting. Berty Technologies receives none of your data, with the exception described under "Pairing relay".

## Glossary

### gno.land

**gno.land** is a public blockchain. Everything written to it (transactions, addresses, amounts, call arguments) is
public, can be read by anyone, and cannot be deleted. The application reaches it through an RPC node, which you
choose in Settings → Network: gno.land mainnet (`rpc.gno.land`) by default, the Onyx test network
(`rpc.onyx.testnets.gno.land`), both run by gno.land, or a node of your own.

### Session key

The **session key** is a key the application creates on your phone. Your gno.land account, from your computer,
authorises it on chain with an expiry, the actions it may take and a spend limit. It never leaves your phone.

### Pairing relay

The **pairing relay** lets the application reach gnokey-pair on your computer ("Send to my computer", "Get from
my computer"). The default relay, `gnokey-pair.berty.io`, is run by Berty Technologies; you can set another one in
Settings, and a code you scan may name its own.

## Data kept only on your device

- The session key, in the device's secure storage (Keychain on iOS, Keystore on Android).
- Settings (network, relay, appearance, gas margins).
- A history of the transactions you signed from the application.

Uninstalling the application, or clearing its data, deletes all of this.

## Data sent by the application

| Data | To | When | Why |
|---|---|---|---|
| Account and session queries (your gno.land addresses), gas estimates | the RPC node you chose | while the app is open | show your session, balance and spend |
| Transactions you sign: your addresses, the realm called, its arguments, amounts | the RPC node you chose, then the gno.land network | when you sign | the transaction you asked for |
| A transaction for your computer to sign, encrypted on your phone | the pairing relay | when you use "Send to my computer" | reach gnokey-pair |
| A text a web application asks you to sign to prove an account is yours, with that application's address, encrypted on your phone | the pairing relay | when you accept such a sign-in request | your computer signs it |
| A request for the account to use, encrypted on your phone; your computer answers with its address and key name | the pairing relay | when you use "Get from my computer" | fill in your account |

As with any internet connection, the RPC node and the relay see your IP address.

**The pairing relay cannot read what passes through it.** Your phone and your computer agree on a key from the code
gnokey-pair shows (SPAKE2), and every message is encrypted end to end with it. The relay only passes messages
between the two while a pairing is open; a pairing can stay open for several requests until you or your computer
end it. It deletes a pairing when it ends, or at the latest about 15 minutes after its last message, and it does not
record IP addresses.

The default relay is reached through Cloudflare, which carries the connection and, like any network provider, sees
your IP address. Cloudflare processes it under its own [privacy policy](https://www.cloudflare.com/privacypolicy/).

## Who receives your data

- **The operator of the RPC node you chose** receives your queries and transactions, under its own terms.
- **The gno.land network**: a transaction you sign is public and permanent. Neither Berty Technologies nor anyone
  else can change or delete it.
- **Berty Technologies**, as the operator of the default pairing relay, receives encrypted messages it cannot read,
  as described above, and **Cloudflare**, which carries the connection to it.
- **The web application that sent a request**, when you accept it (GnoConnect): it receives the answer you
  approved, such as your address, a signature proving that address is yours, a transaction hash or a signed
  transaction.

Berty Technologies does not sell your data or share it with anyone.

## Permissions and device features

The application uses the internet connection. It uses the **camera** only to scan the code gnokey-pair shows; the
images stay on the phone. On iOS it asks for **local network** access only if you use a relay on your local network.
It does not use the microphone, your contacts, your photos, your location or any advertising identifier.

## Deleting your data

In Settings you can delete the session key; revoke the session from your computer with gnokey so that it can no
longer be used on chain. Uninstalling the application deletes everything it keeps on the device. Data written to
the gno.land blockchain cannot be deleted by anyone.

## Children

The application is not directed at children.

## Contacts

If you want to reach us, or you have questions about this privacy policy, please get in touch with us at:

- Email: contact@berty.tech
- Postal mail: Berty Technologies, 96 Boulevard Bessières, 75017 Paris, FRANCE
