# Runbook: YubiKey PIV setup en macOS

Procedimiento para resetear PIV, generar una clave ECCP384 en el slot 9a,
emparejar con la cuenta de macOS y activar smart card enforcement.

- Hardware: YubiKey 5 serie, serial `36922751`, firmware `5.7.4`
- Herramientas: `ykman 5.9.1` (Homebrew), macOS con `sc_auth`
- Slots 9a–9e vacíos antes de empezar (reset no destruye nada)

> **Antes de empezar.** Ten un segundo método de acceso disponible
> (otra cuenta admin con contraseña, sesión SSH abierta, o el FileVault
> recovery key) **antes** de activar enforcement. Si pierdes/rompes la
> YubiKey y no hay fallback, te quedas fuera del equipo.

---

## 0. Verificación

```bash
ykman --version
ykman list
ykman info
ykman piv info
```

Confirma que `Serial: 36922751` y `Firmware version: 5.7.4` aparecen, y
que los slots 9a–9e están vacíos en `ykman piv info`.

---

## 1. Reset de la aplicación PIV

Vuelve PIN a `123456`, PUK a `12345678` y la management key al default
de fábrica.

```bash
ykman piv reset
```

Confirma `y` cuando lo pida.

---

## 2. Nuevas credenciales PIV

Guarda los tres valores en tu password manager **antes** de seguir.
Pierde el PUK y un PIN bloqueado solo se recupera con otro reset
(que borra los certs).

### 2.1 PIN (6–8 dígitos/chars)

```bash
ykman piv access change-pin
# current: 123456
# new:     <tu PIN>
```

### 2.2 PUK (6–8 chars)

```bash
ykman piv access change-puk
# current: 12345678
# new:     <tu PUK>
```

### 2.3 Management Key

En firmware 5.7+ el default de `--generate` es AES-192. Con `--protect`
la management key queda almacenada en un objeto PIN-protected dentro de
la YubiKey: futuras operaciones admin solo piden PIN, no la key cruda.

```bash
ykman piv access change-management-key \
  --algorithm AES192 \
  --generate \
  --protect \
  --touch
```

- `--protect`: guarda la key en el token, protegida por PIN.
- `--touch`: exige tocar el botón para operaciones admin (recomendado).
- Te pedirá la management key actual: usa el default
  `010203040506070801020304050607080102030405060708`.

Si prefieres anotar la management key en vez de `--protect`, omite
`--protect` y `ykman` la imprimirá una sola vez. Guárdala como secret
crítico.

---

## 3. Generar clave ECCP384 + cert autofirmado en slot 9a

Slot 9a = PIV Authentication, el que usa macOS para login.

```bash
# 3.1 Genera la clave en el token y exporta la pública
ykman piv keys generate \
  --algorithm ECCP384 \
  --pin-policy ONCE \
  --touch-policy CACHED \
  9a /tmp/yk-9a-pub.pem

# 3.2 Cert autofirmado en el mismo slot
ykman piv certificates generate \
  --subject "CN=Luis PIV Auth,O=Personal,C=US" \
  --valid-days 3650 \
  9a /tmp/yk-9a-pub.pem

# 3.3 Verifica
ykman piv info
ykman piv certificates export 9a /tmp/yk-9a-cert.pem
openssl x509 -in /tmp/yk-9a-cert.pem -noout -subject -dates -text | head -40
```

Notas de policy:
- `pin-policy ONCE`: pide PIN una vez por sesión de la card.
- `touch-policy CACHED`: pide touch, lo cachea ~15s para encadenar
  operaciones (login + sudo seguidos sin doble toque).
- Si quieres máxima fricción usa `ALWAYS` en ambos.

---

## 4. Emparejar con la cuenta macOS

Cierra cualquier prompt de "Pair this card" que muestre macOS y hazlo
desde CLI para tener control:

```bash
# Lista identidades visibles del token
sc_auth identities

# Toma el hash de la cert del slot PIV Authentication (9a) y empareja
sc_auth pair -u "$(whoami)" -h <HASH_DEL_PASO_ANTERIOR>

# Verifica el pairing
sc_auth list -u "$(whoami)"
```

Prueba **sin cerrar la sesión actual**:

```bash
# En otra Terminal, fuerza un sudo que use smart card
sudo -k
sudo whoami
```

Debe pedirte el PIN de la YubiKey en lugar de la contraseña de macOS.

Si algo falla, despareja con `sc_auth unpair -u "$(whoami)" -h <HASH>`
y revisa logs:

```bash
log show --last 5m --predicate 'subsystem == "com.apple.CryptoTokenKit"' --info
```

---

## 5. Smart card enforcement

> **Stop.** No actives esto sin haber probado paso 4 con éxito y sin
> tener un fallback (otra cuenta admin sin enforcement, o sesión SSH).

### 5.1 Habilitar smart card como método de login del sistema

```bash
sudo security authorizationdb smartcard enable
```

### 5.2 Forzar smart card para tu usuario

Lo correcto es un configuration profile con el payload
`com.apple.security.smartcard` y `enforceSmartCard = true`. Para uso
personal, esta preferencia equivalente funciona en macOS 12+:

```bash
sudo defaults write /Library/Preferences/com.apple.security.smartcard \
  enforceSmartCard -bool TRUE

sudo defaults read /Library/Preferences/com.apple.security.smartcard
```

Reinicia la sesión (logout) y verifica que el login pide PIN de YubiKey.

### 5.3 Rollback de emergencia

Si quedas fuera, desde una cuenta admin de fallback (o modo recovery):

```bash
sudo defaults delete /Library/Preferences/com.apple.security.smartcard enforceSmartCard
sudo security authorizationdb smartcard disable
sc_auth unpair -u <usuario> -h <hash>
```

---

## 6. Checklist final

- [ ] `ykman piv info` muestra cert en 9a con algoritmo ECCP384
- [ ] PIN, PUK y management key (o confirmación de `--protect`)
      guardados en password manager
- [ ] `sc_auth list -u $(whoami)` muestra el pairing
- [ ] `sudo whoami` pide PIN, no contraseña
- [ ] Fallback de acceso confirmado (segunda cuenta admin / SSH /
      FileVault recovery key)
- [ ] Solo entonces: `enforceSmartCard = TRUE` y logout para verificar
