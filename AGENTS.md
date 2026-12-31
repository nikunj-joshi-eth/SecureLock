# SecureLock maintenance

- Launch the encrypted desktop vault with `python main.py`. Keep the historical `securelock.py` CLI isolated. It saves both the master password and entries in plaintext.
- Use fictional credentials and temporary vaults in tests. Never commit vault data, keys, logs or screenshots containing credentials.
- Preserve the educational warning and document any vault format change and migration steps in SECURITY.md and INTERFACES.md.
- From the root, install with `python -m pip install -r requirements.txt`. Run `python -m unittest discover -s tests -v` and `python -m pip check`. Follow GUI_MANUAL_TESTS.md for desktop changes.
