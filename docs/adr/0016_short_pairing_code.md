# 0016 One short pairing code, issued while Slyyd runs

Status: proposed · Date: 2026-12-28 · Amends: 0005 (P7 code format, pairing token length) · Closes: none

## Context

- Today's pairing code is the JSON object of 0005: `{"slyy":1,"url","token","exp","spki","spki_next"}`. For a 13-character host name that is 254 characters with braces and quotes. People copy it incompletely, and chat programs change its quotes.
- An ordinary user should paste one string, see which server it belongs to, and confirm.
- Every DART is independent. There is no service that knows all DARTs, and pairing must not need one.
- Slyyd issues codes in two ways: `--pair` at start, which interrupts every connected user, and `device/issuePairing`, which needs a paired `owner` device. An operator on the server has only the restart.
- What must stay: WebPKI certificate for the host name, SPKI pin checked before the token is sent, single use, at most 10 minutes, role ceiling, hashes only on the server, device list and revoke.

## Part 1: the code

### Options

| Option | Length (13-character host) | Verdict |
| --- | --- | --- |
| Bare UUID | 36 | Does not say which DART it belongs to. Needs a central directory that sees every pairing, and is a single point of failure for all customers. Rejected |
| Host name and secret in clear, `host/secret` | about 40 | Chat programs turn it into a link and open it, which sends the secret to a web server log. No pin, so the first connection rests on WebPKI alone: weaker than 0005. Rejected |
| Host name and secret; the server proves its key with a MAC made from the secret | about 52 | Keeps the pin, but adds a protocol step before authentication, on both sides. More to build and to review for 25 characters less. Rejected |
| **A: packed code, 128-bit token and pin** | **77** | **Recommended.** Everything Haven needs is inside. No additional request, no new endpoint |
| A': packed code, today's sizes, both pins | 163 | Same as A without any change to the sizes in 0005, but twice as long |

### Decision (proposed): option A

`slyy_` followed by unpadded base64url of:

| Bytes | Field |
| --- | --- |
| 1 | format version, `1` |
| 4 | expiry, Unix seconds, big endian |
| 16 | first half of the SHA-256 of the current key's SPKI |
| 16 | random token |
| 1 to 253 | host name, lower case ASCII, with `:port` only if it is not 443 |
| 4 | first bytes of the SHA-256 of everything before, prefix included |

- **Meaning.** The code stands for `wss://<host>/v1/racp/ws` and the pairing token `ppt1.<base64url of the 16 bytes>`. From there on pairing runs as in 0005, unchanged. There is no short form for a connection without TLS or without a pin.
- **128 bits.** The token is accepted once, for at most 10 minutes, and guessing is throttled per address. The pin has to resist finding a second key with the same hash, which is 2^128 work. Device tokens stay at 256 bits.
- **The full pins.** After the pin in the code matched, Haven stores the full SPKI hash it saw. The next key's pin comes in the answer to `connection/pair`, over the connection that was just verified: `PairResult` gains the optional field `spkiNext`. Stored pairings look as they do today, so an older Haven can still read them after a rollback.
- **Checksum.** It finds incomplete copies before anything is sent. It is no protection against a forged code, and nothing relies on it as one.
- **Confirmation.** Haven shows the server name and the time left, and connects only after the user confirms. A forged code can name any server, as it can today; the visible name is the protection.
- **Unknown version, bad checksum, expired:** three different messages, all before a connection. Used and unknown codes stay indistinguishable for the client, as today.
- **Old codes.** Haven keeps accepting the JSON object, and the bare `ppt1.` token with a URL. Slyyd can still print the JSON object, which the mobile apps scan. `haven.v1` keeps its field `code`; only its description changes.
- **Secrets.** A short code is a secret for its lifetime. It is never written to a log, an error message, an argument list or a URL. `slyy_` gives secret scanners something to look for.

## Part 2: issuing a code while Slyyd runs

### Options

| Option | Verdict |
| --- | --- |
| `--pair` at start (today) | Interrupts all users and voids the other unused codes. Stays for the first start |
| Signal, code written to a file | No roles or lifetime, no answer on failure, and the secret lands on disk. Rejected |
| `owner` device credential kept on the server for a script | A permanent and powerful secret in place of a short-lived one. Rejected |
| HTTP endpoint on loopback | Every local process can reach it, the agent's user included, so it needs a secret of its own. Rejected |
| **B: command `slyyd pair`, over a socket in the data directory** | **Recommended** |

### Decision (proposed): option B

- `slyyd pair --data-dir <dir> [--roles controller,approver] [--minutes 10] [--json]` prints the code to standard output and nothing anywhere else.
- Slyyd listens on a Unix socket in its data directory (directory 0700, socket 0600) and also asks the kernel who is connecting. Only its own user and root are served. The agent's user is refused by both.
- The socket does this one thing. It cannot list, revoke or change anything, and nothing of it is reachable from the network.
- Limits are the ones that exist: 30 seconds to 10 minutes, at most 32 unused codes, single use. The audit log records `pairing.issued` with `by: "local"`, roles and expiry, never the code.
- The default of this command is 10 minutes, the maximum of 0005, because the code usually has to reach another person first.

## Several DARTs

- A code names its own DART. Two customers' servers share nothing, and neither learns about the other.
- A code from one DART is useless at another: the name, the pin and the token are all different.
- Haven keeps one DART per OS user (0005, P6). Pairing with a second one replaces the first after confirmation. Several at once is a separate decision.

## Consequences

- Hub: `PairResult.spkiNext` (optional) in `racp.v1`, description and example in `haven.v1`, fixtures.
- Slyyd: 16-byte pairing tokens for short codes, the encoder, the socket and the command.
- Haven: a decoder in `haven-core`, storing the full hash of the key it saw and never the 16 bytes from the code, the server name in the window before connecting. `havend` has about 13 kB left below its limit; the change has to fit.
- Mobile and desktop: nothing now. They can move to the short code later, a QR code of 77 characters is also easier to scan.
- Rollout: Haven first, then Slyyd. An older Haven refuses a short code as "not a pairing code"; `--json` serves it.

## Open for the decision

1. Option A (77 characters, 128-bit values) or A' (163, sizes of 0005 unchanged).
2. Option B, the local command.
