# Templ Issue Template

A minimal Go and templ project for reproducing templ issues. It renders one template from `templates/`.

## Install

Requires Go 1.24.5 or later. Use GitHub’s Fork button, clone your fork, then install the tools:

```bash
go mod tidy
go install github.com/a-h/templ/cmd/templ@v0.3.924
go install github.com/magefile/mage@latest
go install github.com/air-verse/air@v1.62.0
```

## Development

```bash
mage dev
```

`mage dev` watches the templ files and regenerates Go code, while Air rebuilds and restarts the app on changes. Stop it with Ctrl+C.
