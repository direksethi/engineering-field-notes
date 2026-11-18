# Rotating an encryption key that you cannot read

Some platforms store environment variables as write-only: once set, a value can be overwritten but never read back, by the CLI, the API or the dashboard. That is good practice, and it turns one routine task into a puzzle: renaming or migrating a variable that holds key material.

For plain configuration you know the value, so a rename is delete and add. For a key that decrypts rows already in the database, you cannot copy it anywhere. Only a running deployment can read it.

## The procedure that worked

Rotate instead of copying, and do the re-encryption inside the deployment.

1. Generate a new key locally and set it under the **new** variable name. Leave the old variable in place.
2. Ship a one-off route, guarded by a single-use token, that runs inside the deployment. It builds a keyring from both variables and re-seals every row from the old key to the new one.
3. Make it idempotent: select only rows whose `key_id` is not the active key, so a retry resumes where it stopped. Return counts, never plaintext.
4. Call it once. Verify with `select key_id, count(*) from ... group by 1` that only the new id remains.
5. Delete the old variable and the route, redeploy, and confirm the route returns 404.

The old key never leaves the server and no credential passes through a terminal or a chat log.

## Design choices this depends on

- Every ciphertext row stores the id of the key that sealed it. Without that, rotation is all or nothing and cannot be resumed.
- Ciphertext moves between keys by decrypting and re-encrypting in memory, in one process, in one transaction per batch.

## Two things that do not need this

- A database role's password can be reset with `alter role ... password ...` and rebuilt into the connection string.
- Renaming a Postgres role keeps its SCRAM verifier, so the existing password continues to work.
