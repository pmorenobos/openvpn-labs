# Comandos - Video 121

Comandos utilizados durante el laboratorio para crear un servidor OpenVPN en Windows usando Easy-RSA, certificados de cliente/servidor y `tls-crypt-v2`.

> ⚠️ Este material es educativo. Ajusta nombres, rutas, puertos, certificados y llaves según tu laboratorio.
>
> ⚠️ No publiques claves privadas reales, archivos `.key`, `.p12`, contraseñas ni certificados de producción en GitHub.

---

## 1. Creación de certificados con Easy-RSA

Entrar a la carpeta de Easy-RSA:

```cmd
cd "C:\Program Files\OpenVPN\easy-rsa"
```

Iniciar Easy-RSA:

```cmd
EasyRSA-Start.bat
```

Inicializar la PKI:

```cmd
./easyrsa init-pki
```

Crear la CA:

```cmd
./easyrsa --req-cn="CA_OVPN" build-ca
```

Validar información básica del certificado CA:

```cmd
openssl x509 -in pki/ca.crt -noout -subject -issuer -dates
```

Validar algoritmo y curva utilizada por el certificado CA:

```cmd
openssl x509 -in pki/ca.crt -text -noout | grep -E "Public Key Algorithm|ASN1 ID|NIST CURVE"
```

---

## 2. Crear certificado tipo servidor

Generar solicitud de certificado para el servidor:

```cmd
./easyrsa gen-req CA_OVPN_SRV nopass
```

Firmar certificado como tipo servidor:

```cmd
./easyrsa sign-req server CA_OVPN_SRV
```

Generar CRL:

```cmd
./easyrsa gen-crl
```

---

## 3. Crear certificado para `cliente1` con clave

Generar solicitud de certificado para `cliente1`:

```cmd
./easyrsa gen-req cliente1
```

Firmar certificado como tipo cliente:

```cmd
./easyrsa sign-req client cliente1
```

> Nota: en este caso `cliente1` queda protegido con contraseña en su llave privada.

---

## 4. Crear certificado para `cliente2` sin clave

Generar solicitud de certificado para `cliente2` sin contraseña:

```cmd
./easyrsa gen-req cliente2 nopass
```

Firmar certificado como tipo cliente:

```cmd
./easyrsa sign-req client cliente2
```

Salir de la consola de Easy-RSA:

```cmd
exit
```

---

## 5. Crear llaves estáticas con OpenVPN `tls-crypt-v2`

Crear llave `tls-crypt-v2` para el servidor:

```cmd
"C:\Program Files\OpenVPN\bin\openvpn.exe" --genkey tls-crypt-v2-server "C:\Program Files\OpenVPN\easy-rsa\tls-crypt-v2-server.key"
```

Entrar a la carpeta de Easy-RSA si no estás dentro de ella:

```cmd
cd "C:\Program Files\OpenVPN\easy-rsa"
```

Crear llave `tls-crypt-v2` para `cliente1`:

```cmd
"C:\Program Files\OpenVPN\bin\openvpn.exe" --tls-crypt-v2 tls-crypt-v2-server.key --genkey tls-crypt-v2-client cliente1-tls-crypt-v2.key
```

Crear llave `tls-crypt-v2` para `cliente2`:

```cmd
"C:\Program Files\OpenVPN\bin\openvpn.exe" --tls-crypt-v2 tls-crypt-v2-server.key --genkey tls-crypt-v2-client cliente2-tls-crypt-v2.key
```

> Nota: `tls-crypt-v2-server.key` se queda en el servidor.  
> Cada cliente debe recibir su propia llave `tls-crypt-v2-client`.

---

## 6. Archivos requeridos para configurar el servidor OpenVPN

Archivos requeridos en el servidor:

```text
servidor.ovpn
ca.crt
CA_OVPN_SRV.crt
CA_OVPN_SRV.key
crl.pem
tls-crypt-v2-server.key
```

> ⚠️ `CA_OVPN_SRV.key` y `tls-crypt-v2-server.key` son archivos sensibles.  
> No deben publicarse en GitHub.

---

## 7. DynDNS - Actualizar certificados del cliente Dyn

Referencia oficial:

```text
https://help.dyn.com/update-client-certificate-workaround.html
```

Entrar a la carpeta del cliente Dyn:

```powershell
cd 'C:\Program Files (x86)\Dyn\Updater'
```

Crear respaldo del archivo actual:

```powershell
Copy-Item cacerts.txt cacerts.txt.bak
```

Descargar certificados actualizados:

```powershell
Invoke-WebRequest -Uri https://curl.se/ca/cacert.pem -OutFile cacerts.txt
```

---

## 8. Archivos requeridos en los clientes OpenVPN

Cada cliente debe recibir sus archivos correspondientes.

Archivos para `cliente1`:

```text
ca.crt
cliente1.crt
cliente1.key
cliente1-tls-crypt-v2.key
cliente.ovpn
```

Archivos para `cliente2`:

```text
ca.crt
cliente2.crt
cliente2.key
cliente2-tls-crypt-v2.key
cliente.ovpn
```

> ⚠️ Los archivos `.key` son privados.  
> No deben compartirse públicamente ni subirse a GitHub.

---

## 9. Notas importantes

- `ca.crt` es el certificado de la autoridad certificadora.
- `CA_OVPN_SRV.crt` es el certificado público del servidor.
- `CA_OVPN_SRV.key` es la llave privada del servidor.
- `clienteX.crt` es el certificado público del cliente.
- `clienteX.key` es la llave privada del cliente.
- `crl.pem` permite al servidor validar certificados revocados.
- `tls-crypt-v2-server.key` protege el canal de control del servidor.
- `clienteX-tls-crypt-v2.key` protege el canal de control de cada cliente.

---

## 10. Advertencia final

Este laboratorio está enfocado en aprendizaje y pruebas controladas.

Antes de usar estos comandos en producción:

- Valida nombres de certificados.
- Revisa rutas de instalación.
- Protege llaves privadas.
- Usa contraseñas seguras.
- Respalda la PKI.
- No publiques archivos sensibles.
