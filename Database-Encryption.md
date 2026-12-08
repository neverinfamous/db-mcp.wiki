# Migrating to Encrypted SQLite (SQLCipher)

This guide covers how to encrypt an existing `db-mcp` plaintext SQLite database for use with the `DB_ENCRYPTION_KEY` feature (Encryption at Rest).

> [!WARNING]
> Encryption is only supported when running the Native (`better-sqlite3`) backend. WASM (`sql.js`) is incompatible with SQLCipher.

## Prerequisites

At runtime, `db-mcp` dynamically imports the optional `better-sqlite3-multiple-ciphers` package (installed automatically unless optional dependencies are skipped). To encrypt an existing plaintext database, you will also need the `sqlcipher` command-line utility installed on your system:

- **macOS**: `brew install sqlcipher`
- **Ubuntu/Debian**: `sudo apt-get install sqlcipher`
- **Windows**: Download from [zetetic.net/sqlcipher](https://www.zetetic.net/sqlcipher/open-source/) or use WSL.

## Encryption Steps

If you have an existing database named `data.db` and you want to encrypt it:

1. Open your terminal and create a new encrypted database file:

   ```bash
   sqlcipher encrypted_data.db
   ```

2. Set the encryption key for the new database (this must be done first):

   ```sql
   sqlite> PRAGMA key = 'your-super-secret-key-here';
   ```

   For a raw 256-bit hex key instead of a passphrase, use `PRAGMA key = "x'<64-hex>'";` (or `PRAGMA hexkey = '<64-hex>';`).

3. Attach your existing plaintext database:

   ```sql
   sqlite> ATTACH DATABASE 'data.db' AS plaintext KEY '';
   ```

4. Export the plaintext data into the encrypted database:

   ```sql
   sqlite> SELECT sqlcipher_export('main', 'plaintext');
   ```

5. Detach the plaintext database and exit:
   ```sql
   sqlite> DETACH DATABASE plaintext;
   sqlite> .quit
   ```

Your `encrypted_data.db` is now fully encrypted.

## Running db-mcp with Encryption

To start `db-mcp` using your newly encrypted database, set the `DB_ENCRYPTION_KEY` environment variable or use the `--encryption-key` flag alongside `--sqlite-native`:

```bash
DB_ENCRYPTION_KEY="your-super-secret-key-here" \
db-mcp --sqlite-native ./encrypted_data.db
```

Or using CLI flags exclusively:

```bash
db-mcp --sqlite-native ./encrypted_data.db --encryption-key "your-super-secret-key-here"
```

Or with a raw 256-bit hex key in SQLCipher literal syntax (`x'<64-hex>'` or `X'<64-hex>'`; automatically applied via `PRAGMA hexkey`):

```bash
DB_ENCRYPTION_KEY="x'0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef'" \
db-mcp --sqlite-native ./encrypted_data.db
```

## Considerations

- **System Database**: If you set the `DB_ENCRYPTION_KEY` environment variable, your sidecar `SystemDb` (which contains audit logs and metrics) will also be encrypted using that key automatically. Note that passing `--encryption-key` alone encrypts only the main SQLite database; set `DB_ENCRYPTION_KEY` when you also want sensitive queries recorded in `SystemDb` encrypted at rest.
- **Performance**: SQLCipher introduces a slight performance overhead (typically 5-15%) compared to plaintext SQLite due to page-level encryption and decryption.
- **Key Rotation**: To change your encryption key, you must connect to the encrypted database using `sqlcipher`, execute `PRAGMA key = 'old-key';` followed by `PRAGMA rekey = 'new-key';`. You cannot rotate keys directly through `db-mcp`.
