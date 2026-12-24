# qifij

qifij is a Python utility that inspects JSON Web Tokens for aud match issues and returns a precise exit code.

qifij - aud match for JSON Web Tokens, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

Background. Alg none must be rejected, or anyone can forge a token. On top of that, HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Getting it

```sh
pip install git+https://github.com/tahuq/qifij
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qifij sample.jwt
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.jwt"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Base64url drops padding, so standard base64 decoders may fail.
- Clock skew between issuer and verifier needs a small leeway.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed tokens are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on JSON Web Tokens

Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE.

## Sample output

```
qifij [note] token #1: alg none must be rejected, or anyone can forge a token
qifij [note] token #2: HS256 and RS256 confusion lets a public key be used as an HM
qifij [note] token #3: base64url drops padding, so standard base64 decoders may fai
qifij [note] token #4: clock skew between issuer and verifier needs a small leeway
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
