# hristomomcilov-gif.github.io

Static files for DriveHub Personal (Tesla Fleet API, personal use):
- `/.well-known/appspecific/com.tesla.3p.public-key.pem`: public key only (added after export from the tablet's Android Keystore).
- `/drivehub/callback/`: OAuth redirect; forwards `code`/`state` to `drivehub://tesla-callback`.
No secrets live here.
