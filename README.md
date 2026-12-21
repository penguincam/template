# template

The starting point for a new penguincam software repository. It holds the shared git hooks, the `just` recipes that install and check them, and a README that passes the README rule. It is for maintainers who open a new repository in the organization. Status: the hooks and recipes run today, and `just contract-test` checks them.

A repository made from it replaces the title, this text, `repo` in the justfile, `LICENSE` and the License section.

## Start

```sh
gh repo fork penguincam/<repo> --fork-name <repo>-contrib --clone
cd <repo>-contrib
just fork-setup <your-login>
just hooks-install
```

## Tasks

| Task | Command |
|---|---|
| List recipes | `just` |
| Compare hooks with the organization copy | `just hooks-check` |
| Test the hooks | `just hooks-test` |
| Check this README | `just readme-check` |
| Run the repository contract test | `just contract-test` |

## Related

- [.github](https://github.com/penguincam/.github): contributing guide, security policy and git hooks.
- [hardware-template](https://github.com/penguincam/hardware-template): the starting point for a hardware repository.

## Contributing

Read [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md). Pull requests go from a branch on your fork into `dev`. Sign off every commit with `git commit -S -s`. The sign-off certifies the [Developer Certificate of Origin 1.1](https://developercertificate.org/), unmodified. Report a security issue as the [security policy](https://github.com/penguincam/.github/blob/main/SECURITY.md) says.

## License

MIT-0, in `LICENSE`. It covers every file here. A repository made from this template chooses its own license.
