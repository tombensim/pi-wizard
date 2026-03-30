# Install as a Pi extension

`pi-wizard` is available on [npm](https://www.npmjs.com/package/pi-wizard) and can also be installed directly from GitHub.

## Prerequisites

- Pi is installed and working

## Install from npm (recommended)

### Globally in Pi

```bash
pi install pi-wizard
```

### Only for the current project

```bash
pi install -l pi-wizard
```

## Install from GitHub

If you prefer to install directly from source:

### Prerequisites for GitHub install

- the machine running Pi has GitHub access to `tombensim/pi-wizard`
- for a private repository, make sure your Git credentials already work for private clones

Useful checks:

```bash
gh auth status
git ls-remote git@github.com:tombensim/pi-wizard.git
```

### Globally in Pi

```bash
pi install git:github.com/tombensim/pi-wizard
```

### Only for the current project

```bash
pi install -l git:github.com/tombensim/pi-wizard
```

## Verify the package is installed

```bash
pi packages
```

You should see `pi-wizard` in the installed package list.

## Use the demo command

After installation, start Pi and run:

```text
/wizard
```

That launches the built-in demo wizard from this extension.

## Notes for private repositories

- Pi installs the package through Git, so your local Git credentials need access to the private repository.
- If HTTPS access is not enough on your machine, configure SSH access for GitHub first.
- This repository keeps the Pi extension entrypoint under `.pi/extensions/wizard`, so Pi can load it directly from source.
