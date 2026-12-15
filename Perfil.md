[Inicio](https://github.com/sr3m/sonexo/wiki/Home)  /  Cuentas y sincronización  ·  [Abrir Sonexo](https://www.sonexo.app/)

## Usar Google y la contraseña con una misma biblioteca

Si ya tienes canciones guardadas con un usuario de Sonexo, **entra primero con ese usuario**. Crear otro perfil con Google puede dejarte con dos bibliotecas separadas.

1. Abre **Más → Mi perfil** o **Tu música → Mi perfil**. Comprueba que ves tus guardados habituales.
2. Elige **Vincular cuenta de Google**. Confirma la contraseña de Sonexo. Si el perfil original es de Apple, se requiere una sesión de Apple iniciada en los últimos diez minutos.
3. Selecciona una identidad de Google que aún no tenga perfil en Sonexo y completa las verificaciones que solicite Google.
4. Para comprobar la vinculación, guarda una pista de prueba y espera a que se sincronice. Cierra sesión, entra con Google y verifica la pista. Repite con el usuario y la contraseña originales. Ambos accesos deben abrir la misma biblioteca.

Los perfiles ya creados por separado conservan sus datos por separado. La vinculación conserva el método original para eliminar la cuenta. Sonexo admite contraseñas de 12 a 128 caracteres y carece de recuperación por correo para el usuario local. Guarda tu contraseña en un gestor.

## Distinguir los permisos

| Operación | Quién la gestiona | Alcance |
|---|---|---|
| Entrar con usuario | Sonexo | Sesión y biblioteca privada. |
| Entrar con Google o Apple | Proveedor de identidad y Sonexo | Acceso al perfil correspondiente si la instalación habilita el proveedor. |
| Escuchar mediante MusicKit o Spotify | Servicio musical | Autorización de reproducción y suscripción correspondiente. |
| Crear lista privada de YouTube | Google | Permiso de escritura solicitado al exportar. |

Si Google solicita un segundo factor, complétalo en su ventana oficial. Una interrupción después de volver a Sonexo también puede deberse al origen registrado, a la sesión o al almacenamiento. El mensaje de error por sí solo no demuestra un problema con el segundo factor.

## Qué ocurre al guardar desde varios dispositivos

La sesión del servidor tiene una vigencia configurada de 30 días. El perfil mantiene una revisión de preferencias. Entre las claves admitidas están idioma, tema, portadas, pesos, filtros, vista del mapa, ajustes de YouTube, canciones guardadas, galaxias, mezclas, playlists y armonía. La actividad de Mi Órbita viaja en lotes independientes.

Si dos equipos leen la revisión 7 y uno guarda primero, el servidor avanza a 8. La escritura pendiente basada en 7 recibe un conflicto. Antes de repetirla, anota el cambio pendiente, vuelve a cargar el perfil y comprueba qué se guardó. Evita borrar datos locales durante el diagnóstico.

| Síntoma | Qué comprobar |
|---|---|
| Falta el botón de Google | Disponibilidad del proveedor en la instalación y origen web autorizado. |
| Google vuelve a una biblioteca vacía | Identidad de Google elegida y usuario original. Vuelve al método inicial y comprueba los guardados. |
| No se puede vincular | Comprueba si ya hay una identidad vinculada, si Google ya tiene perfil o si expiró la confirmación. |
| Los cambios no aparecen | Verifica la cuenta y la conexión. Si el servidor informa indisponibilidad, espera antes de reintentar. |

[Desarrollo y pruebas](https://github.com/sr3m/sonexo/wiki/Desarrollo) · [API y diagnóstico](https://github.com/sr3m/sonexo/wiki/API)

### Código de referencia

[profiles.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/profiles.js) · [identity.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/identity.js) · [private-json.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/server/private-json.js) · [auth.js](https://github.com/sr3m/sonexo/blob/8fa91268297dc35210a4b867019eb41e333a6e39/api/auth.js)

---

[Mi Órbita](https://github.com/sr3m/sonexo/wiki/Mi-Orbita)  ←  **4 de 9**  →  [Reproducción y video](https://github.com/sr3m/sonexo/wiki/Reproductor)