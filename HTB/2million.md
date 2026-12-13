Esta máquina corresponde a una aplicación web de Hack The Box enfocada en la manipulación de APIs, mediante la cual se logró la intrusión inicial. La escalada de privilegios se realizó aprovechando una vulnerabilidad relacionada con FUSE y OverlayFS (CVE-2023-0386).

**Dificultad:** Easy

**Vulnerabilidades identificadas:**
- CVE-2023-0386 (OverlayFS)
- CVE-2023-4911

**Mecanismo de escalada de privilegios con FUSE (File System in User Space):**

1. Crear un sistema de archivos virtual mediante FUSE respaldado por código que simule contener un único binario propiedad de `root` (UID 0) con el bit SUID activado. Esto es necesario dado que un usuario sin privilegios no puede ejecutar `chmod root:root` ni `chmod +s` en el sistema de archivos real.

2. Ingresar a un nuevo espacio de nombres de usuario (`user namespace`) y de montaje (`mount namespace`) mediante la llamada al sistema `unshare`, con el objetivo de obtener permisos para ejecutar `mount` y crear un sistema de archivos OverlayFS.
    
3. Crear un montaje OverlayFS definiendo:
    - **Directorio `lower`:** el sistema de archivos FUSE creado en el paso 1.
    - **Directorio `upper`:** un directorio con permisos de escritura global, como `/tmp`.
    
4. Forzar la copia del binario SUID desde el sistema de archivos OverlayFS hacia el directorio `upper` (por ejemplo, ejecutando `touch` sobre el archivo). Ante esta acción, el kernel:
    - Detecta la modificación en el sistema de archivos OverlayFS.
    - Lee el binario desde el sistema de archivos FUSE.
    - Interpreta que el archivo posee el bit SUID activo y pertenece a `root` (UID 0), según lo reportado por FUSE.
    - Escribe el archivo conservando dichas propiedades en el directorio `upper` (`/tmp`).

Una vez generado el binario SUID propiedad de `root` en `/tmp`, basta con salir del `user namespace` creado en el paso 2 y ejecutar el binario para obtener privilegios de superusuario.