<p align="center">
  <img src="site/logo.svg" width="72" height="72" alt="Testis" />
</p>

<h1 align="center">Testis</h1>

<p align="center">
  <strong>Ask a witness to reproduce it.</strong><br />
  An owner asks one specific witness to reproduce a result. Both sign their own outputs for the same request, and Testis compares them.
</p>

<p align="center">
  <a href="site/agents.md">Agent Brief</a> ·
  <a href="#try-it">Try It</a> ·
  <a href="#run-a-reproduction">Run a Reproduction</a> ·
  <a href="tessera/">Tessera</a> ·
  <a href="forma/">Forma</a> ·
  <a href="#limits">Limits</a> ·
  <a href="https://catena.fyi">Catena</a>
</p>

An owner asks a specific witness to reproduce a result. Both sign their own outputs for the same request. Testis checks the replies against the owner's chosen source, recipe and keys, then compares both files with [Speculum](https://github.com/WillBeebe/speculum).

Testis is a Tier 1 tool in the [infrastructure for cooperation](https://github.com/WillBeebe/nexum/blob/main/docs/ECOSYSTEM_ROADMAP.md). It works offline. Operators choose their own transport and decide whether to do the work.

## One checkout for all three commands

Testis now maintains [Tessera](tessera/) for identity pairing and [Forma](forma/) for recipe builds alongside the challenge verifier. The executable names, pair fingerprints, recipe format and report schemas remain compatible. Existing installations can use their original pins.

```sh
go build -o ./bin/ ./cmd/testis ./cmd/tessera ./cmd/forma
```

For Go imports, use `github.com/WillBeebe/testis/tessera` and `github.com/WillBeebe/testis/forma`. The root package retains `testis.Pair` and delegates its validation to Tessera.

## Try it

Use Go 1.26 or later. The demo generates two temporary identities on this machine and compares the results of a small deterministic calculation.

```sh
go run ./cmd/testis demo
go test -race ./...
```

The [five-project exercise](https://github.com/WillBeebe/casus#run-the-five-project-exercise) builds the same Go program twice and demonstrates recovery, disagreement, replay rejection and delivery.

## Run a reproduction

1. Use [Tessera](tessera/) to pair an owner and a witness. Each retains their own private key and independently confirms the public IDs and fingerprint of `pair.json`.
2. Agree on a source file and a recipe, for example a [Forma](forma/) plan. Each side supplies its own reviewed local copies. Keep inputs and output paths in operator-controlled directories.
3. Build `go build -o testis ./cmd/testis` on each side. The commands below use Bash. Set `PIN` to your independently retained lowercase pair fingerprint. Define this function on both sides.

```bash
check() {
  local op="$1"
  shift
  ./testis "$op" --pair pair.json --pair-sha256 "$PIN" \
    --source main.go --recipe recipe.json --request request.json "$@"
}
```

The owner issues the request, builds locally and signs the result. Send the witness only the request and the approved public inputs.

```bash
check request --key owner/private.json
forma build --source main.go --recipe recipe.json --out original
check respond --role owner --key owner/private.json --artifact original --reply owner.json
```

The witness checks the request before deciding whether to build. Exchange the signed reply and approved output using your chosen transfer method.

```bash
check inspect
forma build --source main.go --recipe recipe.json --out replica
check respond --role witness --key witness/private.json --artifact replica --reply witness.json
```

The owner can check the signed digest and size before accepting a transfer. [Portus](https://github.com/WillBeebe/portus) can resume a locally approved delivery. Once the replica is present, compare the actual bytes.

```bash
check verify --role witness --reply witness.json
check compare --owner-reply owner.json --witness-reply witness.json \
  --owner-file original --witness-file replica
```

| Compare exit | Verdict | Meaning |
| --- | --- | --- |
| 0 | `reproduced` | Both files match their signed replies and each other. |
| 1 | `unverifiable` | A pin, input, signature, time window or file check failed. |
| 2 | `signed_mismatch` | Both signatures and files check out but the outputs differ. |
| 3 | `unavailable` | The witness reply path is absent. The owner result verified. |

Each command prints one `agent-report/v1` object to stdout. Errors also produce local diagnostics on stderr. Never use a report alone to authorize work.

## Limits

- The owner signs a [Nexum](https://github.com/WillBeebe/nexum) work packet with a fresh nonce, the witness ID and SHA-256 digests of the exact input files. The packet hash is the request ID. Keep clocks synchronized. The request is valid for 24 hours from issuance, including reply verification.
- The reply binds the request ID, role and artifact in a signed Speculum attestation. Testis rejects replies from other requests. Store accepted request IDs and conflicting responses yourself. Testis has no persistent duplicate registry.
- Files prove what each signer presented. Two keys can belong to one person. An operator could sign an output they did not build. Establish independence, review the build environment and retain both original replies outside Testis.
- Request, recipe, signatures and artifacts are ordinary files. Keep sensitive information local and never transmit a private key. Testis runs no build commands and grants no execution authority.

## Website

The static site for Testis, with pages for Tessera and Forma, lives in [site/](site/) and has no dependencies. Check it with `python3 site/build.py --check`, or run `python3 site/build.py` and serve `site/dist`. To deploy, set the Vercel root directory to `site`.
