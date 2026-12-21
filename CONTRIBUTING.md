# Contributing

- Every change keeps `yamllint --strict .` and `ansible-lint` (profile `production`) green.
- New variables go into `defaults/main.yml` with a comment, `meta/argument_specs.yml` and the
  README.
- Behaviour changes come with a Molecule check in the matching scenario's `verify.yml`.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) and are
  signed off (`git commit -s`).
- No AI attribution in commits, pull requests or comments (no `Co-Authored-By` or session
  trailers naming a tool or model, no "Generated with" lines).
