# xTerm — Soporte / Support

Cliente SSH y SFTP nativo para macOS.
Native SSH and SFTP client for macOS.

---

## Español

### Soporte

¿Tienes un problema, una duda o una sugerencia? Abre una incidencia:

**[Abrir una incidencia](https://github.com/BlasoK/xTerm-support/issues/new)**

Para que podamos ayudarte, incluye si puedes:

- Versión de xTerm (menú *xTerm › Acerca de xTerm*).
- Versión de macOS.
- Qué esperabas que pasara y qué pasó en su lugar.
- Los pasos para reproducirlo.

> No incluyas nunca contraseñas, claves privadas ni nombres de host reales en una
> incidencia pública. Sustitúyelos por `ejemplo.com` o `192.0.2.1`.

### Preguntas frecuentes

**¿Dónde se guardan mis contraseñas?**
En tu Mac y solo en tu Mac, cifradas con AES-256-GCM bajo tu contraseña maestra. No
hay servidores, ni cuentas, ni sincronización. Ver la [política de privacidad](PRIVACY.md).

**He perdido la contraseña maestra.**
No se puede recuperar. La clave de cifrado se deriva de ella con PBKDF2-HMAC-SHA256 y
no se guarda en ningún sitio. Sin la contraseña maestra los secretos cifrados no se
pueden descifrar, ni por ti ni por nosotros.

**¿Por qué no acepta mi clave privada RSA?**
La librería SSH que usa la app admite Ed25519 y ECDSA, sin passphrase. Puedes generar
una clave compatible con `ssh-keygen -t ed25519`.

**La app avisa de que la clave del host ha cambiado.**
Es una comprobación de seguridad. Significa que el servidor presenta una identidad
distinta a la que aceptaste antes. Puede ser una reinstalación legítima del servidor o
alguien interponiéndose en la conexión. No se ha enviado ninguna credencial. Confírmalo
con el administrador del servidor antes de aceptar la clave nueva.

**¿Puedo importar mis conexiones de otro cliente?**
Sí, desde un CSV exportado (Termius, mRemoteNG, SecureCRT, Royal TS…) o desde tu
`~/.ssh/config`. En el diálogo de importación puedes descargar una plantilla CSV con
todas las columnas que la app reconoce.

---

## English

### Support

Found a problem, have a question or a suggestion? Open an issue:

**[Open an issue](https://github.com/BlasoK/xTerm-support/issues/new)**

To help us help you, please include if you can:

- Your xTerm version (*xTerm › About xTerm* menu).
- Your macOS version.
- What you expected to happen and what happened instead.
- Steps to reproduce it.

> Never include passwords, private keys or real host names in a public issue.
> Replace them with `example.com` or `192.0.2.1`.

### Frequently asked questions

**Where are my passwords stored?**
On your Mac and only on your Mac, encrypted with AES-256-GCM under your master
password. There are no servers, no accounts and no sync. See the
[privacy policy](PRIVACY.md).

**I lost my master password.**
It cannot be recovered. The encryption key is derived from it with PBKDF2-HMAC-SHA256
and is never stored anywhere. Without the master password the encrypted secrets cannot
be decrypted — not by you, and not by us.

**Why won't it accept my RSA private key?**
The SSH library the app uses supports Ed25519 and ECDSA, without a passphrase. You can
generate a compatible key with `ssh-keygen -t ed25519`.

**The app warns that the host key changed.**
That is a security check. It means the server is presenting a different identity than
the one you accepted before. It may be a legitimate server reinstall, or someone
intercepting the connection. No credentials were sent. Confirm with the server's
administrator before accepting the new key.

**Can I import my connections from another client?**
Yes, from an exported CSV (Termius, mRemoteNG, SecureCRT, Royal TS…) or from your
`~/.ssh/config`. The import dialog lets you download a CSV template with every column
the app recognises.
