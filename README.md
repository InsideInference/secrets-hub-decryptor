# Secrets Hub Offline Decryptor

This repository holds one web page, `index.html`. It opens two kinds of file: a Secrets Hub backup file, for when Secrets Hub itself can't be reached, and a client handoff file, for when someone has sent you one.

- **It works on your device.** You choose a file and enter what opens it. A backup opens with the Master Passphrase or the RecoveryKey. A client handoff file opens with its one-time handoff passphrase. Either one is decrypted right there, in the browser.
- **It makes no network requests.** The page's own security policy (its Content-Security-Policy) tells the browser to block them.
- **It exists for iPhone and iPad.** Safari there only allows the decryption features on a real `https://` page, so opening a saved copy of the file isn't enough. GitHub Pages provides that address without depending on Cloudflare.

> **This repository is public.** It contains no backups, handoff files, passphrases, keys or other secrets. Never add any.

`index.html` is an exact copy of `tools/offline-decrypt.html` in `InsideInference/secrets-hub`. Never edit it here. Changes are made there and then copied over.

## Check that the page is genuine

A SHA-256 digest is a fingerprint of a file: if one character changes, the fingerprint changes.

1. In a terminal, in this repository's folder, run:

   ```sh
   shasum -a 256 index.html
   ```

2. The long code it prints must be exactly:

   ```text
   de5d9da147bbef0bcb90ebb762ee3d6de245a1eb2f43892421f6c37fb589e611
   ```

3. Open `tools/offline-decrypt.sha256` in `InsideInference/secrets-hub` and confirm it shows the same code. The file name beside it there is `offline-decrypt.html`, which is expected. Only the code has to match.

If the codes differ, don't enter your Master Passphrase, RecoveryKey or handoff passphrase in the page.

## Turn on GitHub Pages

This is done once, after `index.html` is on the `main` branch.

1. In this repository on GitHub, open **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the branch **main** and the folder **/ (root)**, then click **Save**.
4. On the same page, confirm that **Enforce HTTPS** is on.

Once GitHub finishes publishing, the page's address will be:

```text
https://insideinference.github.io/secrets-hub-decryptor/
```

Open it on your iPhone or iPad and bookmark it, so you have it before you need it.

## Update the page

Do this whenever `tools/offline-decrypt.html` changes in `InsideInference/secrets-hub`.

1. Copy the file over `index.html` without opening or reformatting it. In this repository's folder, with your own path to `secrets-hub`, run:

   ```sh
   cp /path/to/secrets-hub/tools/offline-decrypt.html index.html
   ```

2. Run `shasum -a 256 index.html` and confirm the code matches the one in `tools/offline-decrypt.sha256` in `secrets-hub`.
3. Replace the code written in this README with the new one.
4. Ship both files to `main`. GitHub Pages then republishes the page.
