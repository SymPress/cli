# Changelog

## 0.4.2 — 2026-12-23

- Keep empty JSON objects such as `"scripts": {}` or `"allow-plugins": {}` in `composer.json`. They were written back as `[]`, which Composer rejects.
- `project:update` leaves `composer.json` untouched when there is nothing to add, and no longer escapes umlauts and other non-ASCII characters.

## 0.4.1 — 2026-12-04

- Install Symfony Console 8.2.0 from the repository lock so local checkouts can generate shell scripts with native directory completion.

## 0.4.0 — 2026-11-23

- Security: new projects default to Starter 1.2.5 instead of 1.1.8, so they include the Starter security fixes from 1.2.2 to 1.2.5. The default is pinned to the commit of tag `v1.2.5` (`b403cc0`); the run stops if the tag resolves to a different commit.
- Security: `agents:md` and `project:update` refuse to write `AGENTS.md`/`CLAUDE.md`, `.gitignore`, `.sympress/project.json` or `composer.json` through a symlink that leaves the project directory. Links inside the project keep working.
- Security: `agents:md` only writes package names and versions from `composer.lock` that match the Composer patterns; other versions are shown as the installed commit.
- Security: catalog VCS repositories are written with `"only"` limited to their packages. `project:update` adds them only with `--allow-template-execution`, now also with `--no-install`.
- Security: `project:update` accepts `--manifest-sha256` and requires it to trust a remote JSON `--manifest` outside `--dry-run`, like `project:create`.
- Security: `project:update` no longer opens a local template repository recorded in `.sympress/project.json` with Git; discovery only uses `https://`, `ssh://` or `git@` URLs from the metadata.
- Fix: `project:update` works for projects created from a manifest template that is not built in, also with `--no-remote-manifest`.
- Fix: a failed `project:create` removes the half-created project (including `.env`) instead of blocking the next attempt.
- Fix: the built-in catalog installs `sympress/mailer` and `sympress/nginx-cache` releases from Packagist instead of `dev-main` from VCS repositories.
- CI: let Dependabot update GitHub Actions pins.

## 0.3.0 — 2026-11-16

- Security: `project:create` with a remote JSON `--manifest` URL and setup enabled now requires `--manifest-sha256`, so the reviewed manifest (setup command, template repository, package repositories) cannot be swapped before the real run. Local manifest files are unaffected.
- Security: `project:update` lists new Composer repositories in its plan and only runs `composer update` with `--allow-template-execution` when a template or manifest catalog adds a VCS repository outside the CLI's built-in catalog. `--no-install` still only patches `composer.json`.
- Security: `agents:md` sends `GITHUB_TOKEN` only to `api.github.com` and no longer forwards it on redirects.
- CI: pin `sympress/workflows` to v1.3.2.

## 0.2.0 — 2026-11-15

- Security: check out starter templates with `core.symlinks=false`. A malicious template could previously use symlinks such as `.env -> ../.bash_aliases` to make `project:create` write outside the project directory, even with `--no-setup`.
- Add `sympress agents:md`: copies the `docs/` folders of the installed SymPress packages, at the commits in `composer.lock`, into `.sympress-docs/` and indexes them in `AGENTS.md` or `CLAUDE.md` for coding agents.

## 0.1.4 — 2026-11-06

- Use the Symfony 8.1.11 security patches released on November 4.

## 0.1.3 — 2026-10-25

- Complete the `directory` argument of `project:create` and `project:update` (and their aliases) with the native Symfony Console 8.2 directory suggestions. Files are not suggested, and Console 8.0 and 8.1 behave as before.
- Pass the Git environment isolation of the Process-based helpers through the constructor, so static analysis passes with Symfony Process 8.0 as well.

## 0.1.2 — 2026-10-09

- Require Symfony Process 8.0.5 or newer to exclude CVE-2026-24739 from consumer dependency resolution.

## 0.1.1 — 2026-10-06

- Use stable Starter 1.1.8 for new projects instead of the removed development branch.
- Keep the requested version and verified commit fixed while loading repository catalogs. A catalog's default version is metadata; its repository and package identity must still match.
- Cover default and explicitly selected tagged templates without creating files during dry runs.
