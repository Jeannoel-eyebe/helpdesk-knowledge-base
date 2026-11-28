# Contributing

Additions are welcome as pull requests. The bar is the same as a procedure you would hand to a new analyst: accurate, scoped, and safe to publish.

## What belongs here

- A repeatable helpdesk incident or request, with a way to tell that it worked.
- A template the desk can copy into a ticket.
- A correction when a command, path, or product behavior is out of date.

## What does not belong here

- Employer runbooks, internal DNS names, IP plans, tenant identifiers, or screenshots from a production admin center.
- Real caller names, real ticket IDs, or copies of phishing messages that include live malicious links.
- Invented statistics, made-up SLA contracts, or claims about how fast a particular company answers.
- Steps that disable antivirus, bypass MFA for convenience, or turn on obsolete protocols such as SMB1.
- Unofficial "PC cleaner" tools, driver sites that are not the device vendor, and BIOS downloads you have not tied to the exact model.

## Incident article shape

1. One H1 title.
2. A metadata table: article ID, product, tier, and last-reviewed date (`YYYY-MM-DD`).
3. The sections `Summary`, `Symptoms`, `Likely causes`, `Gather first`, `Resolution`, `Verify the fix`, `Escalation criteria`, `What to tell the customer`, `Related articles`, and `References`.

Templates can use another shape. Explain who fills them in.

Assign the next free ID in that family (`HD-ACC`, `HD-WIN`, `HD-NET`, `HD-EXC`, `HD-HW`, `HD-VOIP`, `HD-SEC`, `HD-MAC`, `HD-TPL`).

## Files and navigation

- Save the article under `docs/` in the folder that matches the topic. Use lowercase kebab-case names.
- Put desk templates in `docs/desk-templates/`. MkDocs ignores a folder named `templates` because that name is reserved for theme files, so a page saved there never appears on the site.
- Add it to `nav` in `mkdocs.yml`.
- Add a row or bullet to the index in `README.md` and `docs/index.md`.
- Link related pages with relative links (`../networking/dns-flush.md`). MkDocs strict mode fails if a relative link has no target.
- Tag every fenced code block with `powershell`, `cmd`, `bash`, or `text`.

## Style

- Address the analyst as "you."
- Name the product. "Classic Outlook" and "new Outlook" are different applications. "New Teams" and "classic Teams" store cache in different folders.
- Say when a step needs an admin role, and name a typical role rather than assuming every helpdesk login can do it.
- Tell the analyst what not to paste into the ticket (full passwords, full BitLocker recovery keys, phishing URLs).
- Keep sample users on `contoso.com` or clearly fictional names.

## Checks

```bash
python -m pip install -r requirements.txt
mkdocs build --strict --site-dir site
npx --yes markdownlint-cli2@0.24.2 "**/*.md"
```

Pull requests run both checks in GitHub Actions. Fix warnings locally. `--strict` treats MkDocs warnings as failures, including pages left out of the nav.

## License

By contributing, you agree that your contribution is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), the same license as the rest of this repository.
