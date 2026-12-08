# Load Secret Env

GitHub Action that parses a multiline `KEY=VALUE` string in memory (no `.env`
file written to disk), masks every extracted value with `::add-mask::`, exports
each pair to `GITHUB_ENV`, and outputs the space-separated list of loaded keys.

## Usage

```yaml
steps:
  - id: load
    uses: Malix-Labs/GitHub-Action_Load-Secret-Env@v1
    with:
      env: ${{ secrets.APP_ENV }}
  - run: echo "Loaded keys: ${{ steps.load.outputs.keys }}"
```

## Inputs

- `env` (default `""`): multiline `KEY=VALUE` string. Blank lines and `#`
  comments are skipped, trailing `\r` is stripped, and empty values (`KEY=`)
  are skipped. Lines missing `=` or having an empty key fail without echoing
  the line.

## Outputs

- `keys`: space-separated list of exported variable names.
