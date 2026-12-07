# Contributing to ngcn

Use Node.js 20 (the current release workflow version) and npm. Fork the repository and create a focused branch.

```bash
git clone https://github.com/UmairBaig8/ngcn.git
cd ngcn
npm ci
node bin/index.js --help
npm pack --dry-run
```

Test generation in a temporary directory, not an existing application. For example, from a scratch directory run `node /absolute/path/to/ngcn/bin/index.js add button --theme scss --standalone` and inspect the generated files.

Add regression cases for changes to CLI flags, config precedence or templates. Automated regression tests and release gates are tracked in [#5](https://github.com/UmairBaig8/ngcn/issues/5). Do not publish packages while testing contributions.

Submit a focused pull request with reproduction steps, expected output and checks performed. Report security issues privately using [SECURITY.md](SECURITY.md).
