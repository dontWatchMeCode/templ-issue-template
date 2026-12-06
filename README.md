# Templ Issue Template

A minimal Go and templ project for reproducing templ issues. It renders one template from `templates/`, and a mage target runs templ code generation with Air hot reload.

## Install

Requires Go 1.24.5 or later. Fork <https://github.com/dontWatchMeCode/templ-issue-template>, clone your fork, then install the tools:

```bash
go mod tidy
go install github.com/a-h/templ/cmd/templ@latest
go install github.com/magefile/mage@latest
go install github.com/cosmtrek/air@latest
```

## Development

```bash
mage dev
```

`mage dev` watches the templ files and regenerates Go code, while Air rebuilds and restarts the app on changes. Stop it with Ctrl+C.
