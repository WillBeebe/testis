# Try Forma locally

Archived. For new Forma builds, use https://github.com/WillBeebe/catena-kit/tree/main/speculum. These steps reproduce the historical workflow.

Check that a local Go source file, target, Go version and build flags match a shared recipe, then build with fresh caches.

- Source: https://github.com/WillBeebe/testis/tree/main/forma
- Collection: https://catena.fyi (Catena, infrastructure for verifiable multi-agent cooperation)

## Get Forma

These examples use the historical Testis checkout. Use Git and Go 1.26 or newer, and run the examples from the `forma` directory.

```sh
git clone https://github.com/WillBeebe/testis.git
cd testis/forma
```

## Run the demo

The demo compiles the example digest utility in a fresh directory and writes one `agent-report/v1` report. It leaves the executable unrun and discards the build directory.

```sh
go run ../cmd/forma demo
```

## Share a recipe

Write the recipe, then build a local copy from it. A second operator runs the same build command with the exact recipe bytes.

```sh
out=$(mktemp -d)
go build -o "$out/forma" ../cmd/forma
"$out/forma" plan --source examples/digest/main.go --out "$out/recipe.json"
"$out/forma" build --source examples/digest/main.go --recipe "$out/recipe.json" --out "$out/digest"
```

## Limits

Forma does not run the built program or sandbox the build. The operator must trust the local Go toolchain, the host and the chosen source.
