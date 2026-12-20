# Building DOMPurify from a source checkout

The release build includes DOMPurify to sanitize Wordfence preflight notices.
To run the plugin from a Git checkout, use the Node.js version in `.nvmrc` and
run these commands from the plugin root:

```sh
npm ci --ignore-scripts
npm run sync:dompurify
```

`npm run sync:dompurify` copies the readable and minified JavaScript builds, their source
maps, and `LICENSE` from the version locked in `package-lock.json`, then generates
`version.php` for WordPress asset versioning. The output goes in the Git-ignored
`js/vendor/dompurify/` directory. Run the same commands after the lockfile changes.

The PHP integration loads the minified asset before the JDITC login script, unless
`SCRIPT_DEBUG` is enabled, when it loads the readable build. If the sanitizer cannot run,
the login script uses text-only notices instead of inserting untrusted HTML.

Maintainers can enable Dependabot alerts and security updates for the locked npm dependency in the repository settings.
