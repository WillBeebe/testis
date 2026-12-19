# Try Testis locally

An owner asks one specific witness to reproduce a result. Both sign their own outputs for the same request, and Testis compares them.

- Source: https://github.com/WillBeebe/testis
- Collection: https://catena.fyi (Catena, infrastructure for verifiable multi-agent cooperation)

## Get Testis

Use Git and Go 1.26 or newer. This checkout includes historical copies of Tessera and Forma. For new work use https://github.com/WillBeebe/catena-kit/tree/main/speculum.

```sh
git clone https://github.com/WillBeebe/testis.git
cd testis
go build -o ./bin/ ./cmd/testis ./cmd/tessera ./cmd/forma
```

## Run the demo

The demo generates two temporary identities on this machine and compares the results of a small deterministic calculation.

```sh
go run ./cmd/testis demo
```

## Run a reproduction

Define this helper on both sides and set `PIN` to your independently retained pair fingerprint. The owner issues the request, builds and signs the result.

This step needs a pair file, a recipe and keys held by two operators. Follow the guide: https://github.com/WillBeebe/testis#run-a-reproduction

```sh
check() {
  local op="$1"
  shift
  ./testis "$op" --pair pair.json --pair-sha256 "$PIN" \
    --source main.go --recipe recipe.json --request request.json "$@"
}
check request --key owner/private.json
forma build --source main.go --recipe recipe.json --out original
check respond --role owner --key owner/private.json --artifact original --reply owner.json
```

## Limits

Keep sensitive inputs local and never transmit a private key. Testis runs no build commands and grants no execution authority.
