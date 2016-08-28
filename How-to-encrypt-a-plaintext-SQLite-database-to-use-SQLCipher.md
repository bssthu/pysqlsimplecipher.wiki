[How to encrypt a plaintext SQLite database to use SQLCipher](https://discuss.zetetic.net/t/how-to-encrypt-a-plaintext-sqlite-database-to-use-sqlcipher-and-avoid-file-is-encrypted-or-is-not-a-database-errors/868)

## Encrypt

```sh
./sqlcipher plaintext.db
```

```sql
ATTACH DATABASE 'encrypted.db' AS encrypted KEY 'newkey';
SELECT sqlcipher_export('encrypted');
DETACH DATABASE encrypted;
```

## Decrypt

```sh
./sqlcipher encrypted.db
```

```sql
PRAGMA key = 'testkey';
ATTACH DATABASE 'plaintext.db' AS plaintext KEY '';  -- empty key will disable encryption
SELECT sqlcipher_export('plaintext');
DETACH DATABASE plaintext;
```
