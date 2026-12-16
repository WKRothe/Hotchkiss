# AI at Hotchkiss

Password-protected presentation, served by GitHub Pages.

`index.html` is encrypted with [StatiCrypt](https://github.com/robinmoisson/staticrypt) (AES-256, PBKDF2). The readable source is kept locally in `src/` and is never committed.

To re-encrypt after editing `src/index.html` (or to change the password):

```bash
npx staticrypt@3 src/index.html -p '<password>' --short --remember false -d . -t template/password_template.html \
  --template-title "AI at Hotchkiss" \
  --template-instructions "Enter the password to view this presentation." \
  --template-color-primary "#0072C6" --template-color-secondary "#060f22" \
  --template-button "Open"
```

The password page uses a custom template (`template/password_template.html`) with `bg.jpg` as its background. The background is visible to anyone, before the password is entered.
