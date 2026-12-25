# Investigación: cifras de seguridad básica para aplicaciones web

**Fecha de consulta:** 2026-12-24

## Pregunta

¿Las cifras citadas de memoria (Argon2id, cierre por inactividad, TLS, cifrado en reposo) coinciden con las fuentes oficiales? ¿Qué dicen esas fuentes sobre límite de intentos, reglas de claves, entrega y recuperación, cierre de sesiones, segundo factor y registro de accesos?

Este documento entrega evidencia. No decide valores para el producto.

## Cómo leerlo

- **Fuentes:** OWASP Cheat Sheet Series (sin fecha de actualización visible; vale la versión del 2026-12-24), OWASP ASVS 5.0.0 y NIST SP 800-63B-4 (final, julio de 2025; [ficha CSRC](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), fecha 31/07/2025).
- **Citas textuales:** las páginas se leyeron con una herramienta que las convierte y extrae mediante un modelo automático. Las comillas reproducen lo que devolvió. Antes de citarlas en un contrato, cotéjelas a ojo en el enlace.
- **Alcance:** NIST está escrito para agencias federales de EE. UU. OWASP y NIST son guías, no leyes de Panamá; aquí no se revisó ninguna ley.
- **"La fuente no da cifra":** no se encontró número en las partes leídas.

## Cifras verificadas (temas 1 a 4)

| Tema | Lo que se había citado | Lo que dice la fuente | Veredicto | Enlace y sección | Confianza |
|---|---|---|---|---|---|
| 1. Argon2id | 19 MiB, 2 iteraciones; faltaba el paralelismo | Mínimo de 19 MiB, 2 iteraciones, paralelismo 1. Hay combinaciones equivalentes | **Confirmada** y completada (p=1) | [Password Storage, Argon2id](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Alta |
| 2. Inactividad | 15 a 30 min en bajo riesgo; menos en alto | OWASP: 2 a 5 min en alto valor, 15 a 30 min en bajo riesgo. NIST tiene otra escala (ver abajo) | **Confirmada** y completada (alto valor: 2 a 5 min) | [Session Management, Session Expiration](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) | Alta |
| 3. TLS | 1.2 o superior | OWASP: TLS 1.3 por defecto, 1.2 admitido por compatibilidad; 1.0 y 1.1 deben desactivarse | **Confirmada**, con matiz: 1.3 es la preferida | [TLS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html); [ASVS 12.1.1](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x21-V12-Secure-Communication.md) | Alta |
| 4. Cifrado en reposo | AES de 256 bits | AES con al menos 128 bits, idealmente 256; modos autenticados (GCM, CCM) primero | **Corregida**: 256 es lo ideal, no el mínimo | [Cryptographic Storage, Algorithms](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html); [ASVS 11.2.3 y 11.3.2](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x20-V11-Cryptography.md) | Alta |

### 1. Algoritmos de hash de claves ([Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html))

Cita: "minimum configuration of 19 MiB of memory, an iteration count of 2, and 1 degree of parallelism."

| Algoritmo | Parámetros mínimos |
|---|---|
| Argon2id (equivalentes entre sí) | m=47104 (46 MiB), t=1, p=1; **m=19456 (19 MiB), t=2, p=1**; m=12288 (12 MiB), t=3, p=1; m=9216 (9 MiB), t=4, p=1; m=7168 (7 MiB), t=5, p=1 |
| scrypt | N=2^17 (128 MiB), r=8, p=1. Alternativas: 2^16 con p=2; 2^15 con p=3; 2^14 con p=5; 2^13 con p=10 |
| bcrypt | factor de trabajo 10 o más; entrada máxima de 72 bytes |
| PBKDF2 | HMAC-SHA-256: 600.000 iteraciones; HMAC-SHA-512: 220.000; HMAC-SHA-1: 1.400.000 (solo sistemas heredados) |

ASVS 11.4.2 pide una función de derivación aprobada y costosa; en lo leído no fija parámetros.

### 2. Inactividad y duración máxima de la sesión

| Fuente | Inactividad | Duración máxima total |
|---|---|---|
| [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) | "2-5 minutes for high-value applications and 15-30 minutes for low risk applications" (rangos comunes) | Toda sesión debe tenerla. Para quien usa la aplicación toda la jornada: "between 4 and 8 hours" |
| [NIST 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), 2.1.3 (AAL1) | Opcional ("MAY be applied but is not required") | SHOULD no más de 30 días |
| NIST 2.2.3 (AAL2) | SHOULD no más de 1 hora | SHOULD no más de 24 horas |
| NIST 2.3.3 (AAL3) | SHOULD no más de 15 minutos | SHALL no más de 12 horas |
| [ASVS 7.3.1 y 7.3.2](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x16-V7-Session-Management.md) | La fuente no da cifra: según análisis de riesgo | La fuente no da cifra |

AAL es el nivel de garantía de autenticación de NIST (1 básico, 2 con dos factores, 3 con clave criptográfica resistente a suplantación).

**Sesiones largas en móviles:** ninguna de las fuentes leídas da un tiempo propio para móviles.

- OWASP Session Management menciona las sesiones que deben permanecer abiertas mucho tiempo al hablar de renovar el identificador periódicamente ("renewal timeout"), sin cifra. Advierte que no se puede confiar en el cierre del navegador en el celular.
- NIST, sección de sesiones: los secretos de sesión "SHOULD NOT be persistent" (no deberían sobrevivir al reinicio de la aplicación o del equipo).
- [OWASP MASTG, autenticación móvil](https://raw.githubusercontent.com/OWASP/mastg/master/Document/0x04e-Testing-Authentication-and-Session-Management.md): pide terminar la sesión al vencer o al salir; no da minutos.

**Dato relevante para contrastar:** un cierre por inactividad de 4 horas supera los rangos comunes de OWASP y el máximo recomendado por NIST para AAL2 (1 hora). Solo cabe en NIST AAL1, donde la inactividad es opcional. Un cierre de 30 minutos queda en el rango de "bajo riesgo" de OWASP; si la aplicación es o no de bajo riesgo es un juicio que las fuentes dejan a cada quien.

### 3. TLS, redirección y HSTS

- "Web applications must default to TLS 1.3 and may support TLS 1.2 for compatibility." ([TLS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html))
- "TLS 1.0 and TLS 1.1 are formally deprecated by RFC 8996 (March 2021) and must be disabled." (misma fuente)
- Sitios públicos: pueden escuchar en el puerto 80 solo para redirigir de inmediato con "permanent redirect (HTTP 301)", junto con HSTS.
- API: "API endpoints should fail requests made over unencrypted HTTP connections instead of redirecting them."
- [ASVS 12.2.1](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x21-V12-Secure-Communication.md) (nivel 1): TLS en toda conexión con clientes, sin recaída a texto plano.
- [ASVS 3.4.1](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x12-V3-Web-Frontend-Security.md) (nivel 1): HSTS en todas las respuestas, "A maximum age of at least 1 year"; desde nivel 2, también en todos los subdominios.
- [OWASP HSTS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html): su ejemplo usa 2 años (63072000 s); sugiere empezar el despliegue con 86400 s (un día); `preload` puede tener "PERMANENT CONSEQUENCES".

### 4. Cifrado en reposo

- "For symmetric encryption AES with a key that's at least 128 bits", idealmente 256. ([Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html))
- Preferir modos autenticados (GCM, CCM). No escribir las llaves en el código fuente; usar el almacenamiento seguro del sistema o del proveedor.
- En qué capa cifrar (aplicación, base de datos, disco) depende del modelo de amenazas.
- ASVS 11.2.3: "a minimum of 128-bits of security". ASVS 11.3.2: solo cifrados y modos aprobados, como AES con GCM.

## 5. Límite de intentos de clave

| Dato | OWASP | NIST 800-63B-4 |
|---|---|---|
| Número de fallos | La fuente no da cifra | Máximo 100 fallos consecutivos por cuenta; se puede fijar menos (3.2.2) |
| Ventana | La fuente no da cifra | La fuente no da cifra |
| Duración del bloqueo | La fuente no da cifra (menciona diez minutos solo como ejemplo de duración fija) | La fuente no da cifra |

- [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html): hay que definir umbral, ventana y duración; admite demora exponencial. Sobre el bloqueo malintencionado: "care must be taken to prevent it from being used to cause a denial of service by locking out other users' accounts." Sugiere permitir recuperar la cuenta bloqueada con el restablecimiento de clave. En lo leído, cuenta los fallos por cuenta y no por dirección IP.
- NIST 3.2.2: "no more than 100 by disabling that authenticator". Admite esperas crecientes y otras técnicas para "reduce the likelihood that an attacker will lock the legitimate claimant out".
- [OWASP Credential Stuffing](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html): no usar el bloqueo de IP como única defensa; bloqueos temporales; CAPTCHA ante intentos sospechosos. No da umbrales.
- [ASVS 6.1.1 y 6.3.1](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x15-V6-Authentication.md) (nivel 1): documentar los controles y cómo "prevent malicious account lockout". Sin cifra.

## 6. Reglas de claves

| Regla | NIST 800-63B-4, 3.1.1 | ASVS 5.0.0 | OWASP Authentication |
|---|---|---|---|
| Mínimo, clave como único factor | 15 caracteres (SHALL) | 6.2.1 (N1): 8; 15 "strongly recommended" | 15 |
| Mínimo, con segundo factor | Puede ser menor, nunca menos de 8 | 8 | 8 |
| Máximo | Permitir al menos 64 (SHOULD) | No verificado | Al menos 64 |
| Mezcla de tipos de carácter | Prohibida (SHALL NOT) | 6.2.5 (N1): sin reglas de composición | No debe haberlas |
| Cambio periódico | Prohibido (SHALL NOT); forzar si hay evidencia de compromiso | 6.2.10 (N2): no exigirlo | Evitarlo |
| Claves filtradas o comunes | Comparar contra una lista | 6.2.4 (N1): las 3.000 más comunes; 6.2.12 (N2): claves filtradas | Bloquearlas |
| Gestores y pegar | Gestores y autocompletado: SHALL; pegar: SHOULD | 6.2.7 (N1): permitidos | Permitir pegar |

Citas: NIST, "SHALL NOT require subscribers to change passwords periodically". ASVS 6.2.7, "\"paste\" functionality, browser password helpers, and external password managers are permitted." N1 y N2 son los niveles de ASVS.

Enlaces: [NIST](https://pages.nist.gov/800-63-4/sp800-63b.html), [ASVS V6](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x15-V6-Authentication.md), [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).

## 7. Primera clave y recuperación

- [ASVS 6.4.1](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x15-V6-Authentication.md) (N1): claves iniciales o códigos de activación generados al azar que "expire after a short period of time or after they are initially used". Sin cifra.
- ASVS 6.4.3 (N2): el restablecimiento no debe saltarse el segundo factor.
- [OWASP Forgot Password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html):
  - Mensaje igual exista o no la cuenta: "Return a consistent message for both existent and non-existent accounts." Tiempo de respuesta uniforme.
  - Enlace o código: "Single use and expire after an appropriate period." **La fuente no da cifra.**
  - Limitar solicitudes por cuenta; no bloquear la cuenta por solicitudes de clave olvidada.
  - Tras el cambio: avisar por correo (sin incluir la clave), no iniciar sesión automáticamente, y ofrecer invalidar las sesiones o invalidarlas.
  - URL sobre HTTPS, dominio fijo o validado (no tomado del encabezado Host) y política `no-referrer`.
- [NIST](https://pages.nist.gov/800-63-4/sp800-63b.html), recuperación de cuenta: los **códigos** de recuperación emitidos caducan a los 10 minutos por SMS o voz, 24 horas por correo, 21 días por correo postal dentro de EE. UU. continental y 30 días fuera. La recuperación "SHALL cause a notification to be sent to the subscriber". Estas cifras son de códigos, no de enlaces de restablecimiento ni de primera clave.

## 8. Cierre de sesiones

- [ASVS 7.4.2](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x16-V7-Session-Management.md): "terminates all active sessions when a user account is disabled or deleted".
- ASVS 7.4.3: tras cambiar un factor de autenticación, "gives the option to terminate all other active sessions". Es una opción ofrecida, no un cierre obligatorio.
- ASVS 7.4.5: los administradores pueden "terminate active sessions for an individual user or for all users".
- ASVS 7.5.2: el usuario puede ver sus sesiones y terminarlas, tras autenticarse de nuevo.
- ASVS 6.5.6 (N3): poder revocar cualquier factor, incluidos dispositivos, por robo o pérdida.
- [NIST 4.5](https://pages.nist.gov/800-63-4/sp800-63b.html): invalidar con prontitud los autenticadores comprometidos, perdidos o de cuentas que dejan de existir. Trata de autenticadores, no de sesiones.
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html): el cierre debe invalidarse en el servidor; renovar el identificador de sesión tras cambios de clave o de permisos. No trata la cuenta desactivada.

No se encontró un requisito específico de "celular perdido" para sesiones; lo más cercano es ASVS 7.4.5, 7.5.2 y 6.5.6.

## 9. Segundo factor

- **Correo:** NIST 3.1.3, "Email SHALL NOT be used for out-of-band authentication". La prohibición no alcanza a los códigos para validar el correo ni a los de recuperación. ASVS 6.3.6 (N3): el correo no se usa como factor. ASVS 6.6 lo incluye entre los mecanismos inseguros. OWASP MFA: "Relies entirely on the security of the email account, which often lacks MFA."
- **SMS o llamada:** NIST lo clasifica como autenticador restringido (uso permitido con condiciones). ASVS 6.6.1 (N2): solo a números ya validados y ofreciendo alternativas más fuertes; en N3 no se ofrece. OWASP MFA: "Do not use SMS for high-value or PII-handling applications."
- **Aplicación de códigos (TOTP):** OWASP recomienda ofrecerla. NIST 3.2.5: los códigos tecleados a mano "SHALL NOT be considered phishing-resistant". ASVS 6.5.5 (N2): vida máxima de 10 minutos para peticiones fuera de banda y 30 segundos para TOTP.
- **Llave física o passkey:** resistentes a la suplantación según OWASP MFA; NIST exige autenticación criptográfica para ello.
- **Administradores:** OWASP MFA, "Require MFA for administrative or other high privileged users."
- **Códigos de recuperación:** OWASP sugiere entregar varios de un solo uso al activar el segundo factor, sin permitir que la recuperación lo eluda; no da cantidad. NIST: al menos 64 bits aleatorios, guardados con hash, invalidados al usarse. ASVS 6.5.1 (N2): un solo uso; 6.5.4: al menos 20 bits de entropía; 6.5.2: con menos de 112 bits, hash de claves con sal. Las cifras de NIST y ASVS para entropía difieren (64 y 20 bits).

Enlaces: [MFA Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html), [NIST](https://pages.nist.gov/800-63-4/sp800-63b.html), [ASVS V6](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x15-V6-Authentication.md).

## 10. Registro de accesos

- [ASVS 16.3.1](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md): "all authentication operations are logged, including successful and unsuccessful attempts", con el método o factores usados.
- ASVS 16.2.1: cada entrada con "when, where, who, what".
- ASVS 16.2.5: ciertos datos, como credenciales, pueden no estar permitidos en el registro; los tokens de sesión, solo con hash o enmascarados.
- [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html): registrar éxitos y fallos; fecha y hora en formato internacional, origen, identidad si se conoce, tipo de evento, gravedad y descripción. No registrar directamente (quitar, enmascarar, aplicar hash o cifrar): claves, tokens de acceso, llaves de cifrado, cadenas de conexión, identificadores de sesión.
- [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html): registrar y revisar los bloqueos de cuenta.
- **Plazo de conservación:** la fuente no da cifra; depende de obligaciones legales, regulatorias y contractuales.
- **Códigos de un solo uso:** la prohibición de registrarlos no apareció con esas palabras en lo leído; se desprende de tratarlos como credenciales (inferencia propia).

## Lo que no se pudo confirmar

- Número de fallos, ventana y duración de bloqueo recomendados: OWASP no da cifra; NIST solo el tope de 100.
- Caducidad de enlaces de restablecimiento y de la primera clave: sin cifra.
- Tiempo de inactividad o duración máxima específicos para móviles: sin cifra.
- Plazo de conservación del registro de accesos: sin cifra. No se revisó la ley panameña.
- Cierre obligatorio de las demás sesiones al cambiar la clave: ASVS pide ofrecer la opción; OWASP Forgot Password admite preguntar o hacerlo automáticamente.
- Máximo de longitud de clave en ASVS: no apareció en lo extraído.
- Fecha de publicación de ASVS 5.0.0 y fecha de actualización de las Cheat Sheets: no se verificaron.
- La página NIST no se leyó completa: quedaron sin leer partes finales. La página web de MASTG (mas.owasp.org) llegó truncada; se usó su archivo fuente en GitHub.

## Páginas leídas

OWASP Cheat Sheets: Password Storage, Session Management, Authentication, Forgot Password, Multifactor Authentication, Logging, Transport Layer Security, Cryptographic Storage, HTTP Strict Transport Security y Credential Stuffing Prevention. ASVS 5.0.0: V3, V6, V7, V11, V12 y V16. NIST SP 800-63B-4 (por tramos) y su ficha en CSRC. MASTG 0x04e.
