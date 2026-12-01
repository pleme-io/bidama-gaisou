# bidama-gaisou

gaisou (外挿): extrapolation — obligation discovery: from the census, the consumer rows, the registry's debt history and its own text, the relations between obligations (implies, co-occurs, exclusive, trades, fixed-together) and the candidate obligations, each with its counts, its denominator and a tier read from how many independent sources show it

gaisou (外挿): a blue bidama: extrapolation — obligation discovery

## Use

In a project's Bluefile:

```
source("bidama-gaisou", "github:pleme-io/bidama-gaisou", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("gaisou", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/gaisou/gaisou.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/gaisou` with its history.
