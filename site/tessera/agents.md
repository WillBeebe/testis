# Try Tessera locally

Archived. For new Tessera builds, use https://github.com/WillBeebe/catena-kit/tree/main/speculum. These steps reproduce the historical workflow.

Record which public identity belongs to the owner and which to the independent witness, and verify the same pairing before comparing any work.

- Source: https://github.com/WillBeebe/testis/tree/main/tessera
- Collection: https://catena.fyi (Catena, infrastructure for verifiable multi-agent cooperation)

## Get Tessera

These examples use the historical Testis checkout. Use Git and Go 1.26 or newer, and run the examples from the `tessera` directory.

```sh
git clone https://github.com/WillBeebe/testis.git
cd testis/tessera
```

## Run the demo

The demo generates two identities, changes the witness and verifies that the old pair fails under the new fingerprint.

```sh
go run ../cmd/tessera demo
```

## Pair two operators

This local rehearsal uses one computer and needs `jq`. For an independent check, each operator runs only its own key generation on its own host.

```sh
set -eu
work=$(mktemp -d)
go build -o "$work/tessera" ../cmd/tessera
"$work/tessera" keygen --dir "$work/owner" --label owner > "$work/owner-report.json"
"$work/tessera" keygen --dir "$work/witness" --label witness > "$work/witness-report.json"
owner_id=$(jq -er .result.public_id "$work/owner-report.json")
witness_id=$(jq -er .result.public_id "$work/witness-report.json")
"$work/tessera" pair \
  --owner "$work/owner/public.json" --owner-id "$owner_id" \
  --witness "$work/witness/public.json" --witness-id "$witness_id" \
  --out "$work/pair.json" > "$work/pair-report.json"
```

## Limits

Exchange only public files and confirm each full public ID over a channel you already trust. Never distribute private.json.
