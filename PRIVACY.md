# Política de privacidad de xTerm / xTerm Privacy Policy

**Última actualización / Last updated: 25 de julio de 2026 / July 25, 2026**

---

## Español

### Resumen

**xTerm no recopila ningún dato.** No hay cuentas, ni registro, ni servidores propios,
ni sincronización, ni analítica, ni telemetría, ni publicidad. Todo lo que la app
guarda se queda en tu Mac.

### Qué datos guarda la app y dónde

Toda la información se almacena en local, en tu Mac:

| Dato | Dónde se guarda | Cifrado |
|---|---|---|
| Contraseñas y claves privadas de tus servidores | Archivo del vault, en `~/Library/Application Support/xTermMacOS/` | Sí, AES-256-GCM |
| Datos de conexión (host, usuario, puerto, carpetas, notas) | Mismo archivo del vault | Sí, AES-256-GCM |
| Identidades de servidor conocidas (host keys) | Mismo archivo del vault | Sí, AES-256-GCM |
| Preferencias de la app (tamaño del historial, columnas, intervalos) | `UserDefaults` de la app | No (no son datos sensibles) |
| Autorización para desbloquear con Touch ID o Apple Watch | Llavero de macOS, con protección biométrica | Gestionado por macOS |

La clave de cifrado se deriva de tu contraseña maestra con PBKDF2-HMAC-SHA256 y 600.000
iteraciones. La contraseña maestra no se guarda en ningún sitio: si la pierdes, los
secretos cifrados no se pueden recuperar, ni por ti ni por el desarrollador.

### Conexiones de red

La app abre conexiones de red **solo** hacia los servidores SSH que tú configuras, y
solo cuando tú abres una sesión. Son conexiones directas de tu Mac a tu servidor.

No hay ninguna otra conexión: la app no contacta con servidores del desarrollador ni
con terceros, no comprueba actualizaciones por su cuenta y no envía informes de errores.

Lo que ocurre dentro de una sesión SSH (los comandos que escribes, los archivos que
transfieres por SFTP) viaja cifrado entre tu Mac y tu servidor, y no pasa por ningún
sistema del desarrollador. El contenido de esas sesiones no se registra ni se almacena
al cerrarlas.

### Acceso a archivos

La app funciona dentro del *sandbox* de macOS. Solo accede a:

- Los archivos que eliges explícitamente en un diálogo del sistema (subir por SFTP,
  importar un CSV o un `ssh_config`, seleccionar una clave privada).
- Tu carpeta de Descargas, como destino por defecto de las descargas por SFTP.

### Datos de menores

La app no está dirigida a menores y no recopila datos de nadie, incluidos los menores.

### Terceros

La app no integra SDK de terceros que recopilen datos. Usa bibliotecas de código
abierto para el terminal y el protocolo SSH (SwiftTerm, SwiftNIO y SwiftNIO SSH), que
se ejecutan enteramente en tu Mac y no transmiten nada por su cuenta.

### Tus derechos

Como el desarrollador no recibe ni almacena ningún dato tuyo, no hay nada que
solicitar, rectificar o suprimir por nuestra parte. Tus datos están en tu Mac y los
controlas tú: puedes eliminarlos borrando la app y la carpeta
`~/Library/Application Support/xTermMacOS/`.

### Cambios en esta política

Si esta política cambia, se actualizará en esta misma página junto con la fecha de la
última modificación.

### Contacto

Para cualquier duda sobre privacidad, abre una incidencia en
[github.com/BlasoK/xTerm-support](https://github.com/BlasoK/xTerm-support/issues).

---

## English

### Summary

**xTerm collects no data.** There are no accounts, no sign-up, no servers of our own,
no sync, no analytics, no telemetry and no advertising. Everything the app stores stays
on your Mac.

### What the app stores, and where

All information is stored locally, on your Mac:

| Data | Where it is stored | Encrypted |
|---|---|---|
| Passwords and private keys for your servers | Vault file, in `~/Library/Application Support/xTermMacOS/` | Yes, AES-256-GCM |
| Connection details (host, user, port, folders, notes) | Same vault file | Yes, AES-256-GCM |
| Known server identities (host keys) | Same vault file | Yes, AES-256-GCM |
| App preferences (scrollback size, columns, intervals) | The app's `UserDefaults` | No (not sensitive data) |
| Authorisation to unlock with Touch ID or Apple Watch | macOS keychain, with biometric protection | Managed by macOS |

The encryption key is derived from your master password with PBKDF2-HMAC-SHA256 and
600,000 iterations. The master password is never stored anywhere: if you lose it, the
encrypted secrets cannot be recovered — not by you, and not by the developer.

### Network connections

The app opens network connections **only** to the SSH servers you configure, and only
when you open a session. These are direct connections from your Mac to your server.

There are no other connections: the app does not contact the developer's servers or any
third party, does not check for updates on its own and does not send crash reports.

What happens inside an SSH session (the commands you type, the files you transfer over
SFTP) travels encrypted between your Mac and your server, and never passes through any
system belonging to the developer. The contents of those sessions are not logged or
stored once you close them.

### File access

The app runs inside the macOS sandbox. It only accesses:

- The files you explicitly choose in a system dialog (uploading over SFTP, importing a
  CSV or an `ssh_config`, selecting a private key).
- Your Downloads folder, as the default destination for SFTP downloads.

### Children's data

The app is not directed at children and collects no data from anyone, children
included.

### Third parties

The app bundles no third-party data-collection SDKs. It uses open source libraries for
the terminal and the SSH protocol (SwiftTerm, SwiftNIO and SwiftNIO SSH), which run
entirely on your Mac and transmit nothing on their own.

### Your rights

Because the developer never receives or stores any of your data, there is nothing for
us to disclose, correct or delete. Your data lives on your Mac and you control it: you
can remove it by deleting the app and the
`~/Library/Application Support/xTermMacOS/` folder.

### Changes to this policy

If this policy changes, it will be updated on this same page along with the date of the
last modification.

### Contact

For any privacy question, open an issue at
[github.com/BlasoK/xTerm-support](https://github.com/BlasoK/xTerm-support/issues).
