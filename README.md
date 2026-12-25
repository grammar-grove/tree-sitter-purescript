# tree-sitter-purescript

[![CI](https://github.com/grammar-grove/tree-sitter-purescript/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-purescript/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for PureScript, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [postsolar/tree-sitter-purescript](https://github.com/postsolar/tree-sitter-purescript) and detached from its fork network.
Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last
synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- A very long single line parses in quadratic time (about a third of a second at 8 KB): the layout scanner needs the
  column of each token, and tree-sitter computes it by rescanning the line.
- Layouts nest at most 512 deep, because tree-sitter limits the scanner state to 1024 bytes; anything deeper is a
  parse error.
- Haskell-style pattern synonyms are not PureScript and are not parsed.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
