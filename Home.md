Welcome to the devdocs-theme wiki!

# Important notes

## Updates

1. Always test any changes to [@spectrum-css](https://opensource.adobe.com/spectrum-css/index.html) packages: TOCs, main navigation, tables, headings, buttons in tutorials, notes.
1. Typically, updates by Dependabot affect only the development environment and will not break production deployment. Run each npm task to make sure nothing was broken in the development environment.
1. To update the theme within a doc site (devdocs, merchdocs, oms-docs, merchdocs-mbi, pwa), run `rake update:theme` there.
1. Bump the theme version for major updates and updates in Spectrum dependencies. Search places to bump the version: `?ver`, `spec.version`

## Other

1. Each project's background is rendered from a project's `assets/i/home-bg.jpg`