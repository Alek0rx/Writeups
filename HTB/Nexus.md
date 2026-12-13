**Aprendizajes obtenidos:**

* Vhost enumeration: Enumeración de subdominios mediante fuerza bruta sobre virtual hosting basado en nombres (name-based virtual hosting), enviando distintos valores en la cabecera Host del protocolo HTTP.
* Systemd timers y services: Unidades de programación de tareas equivalentes a cron, compuestas por un archivo .timer y un archivo .service.
* Gitea: Plataforma de alojamiento de repositorios Git de código abierto escrita en Go.
* Template repository: Repositorio configurado como plantilla base para generar nuevos repositorios conservando su estructura de archivos y directorios.

**Dificultad:** Easy

**Vulnerabilidades:**

* CVE-2026-38526: Vulnerabilidad de ejecución remota de código (RCE) autenticada en el gestor de contenido Krayin (versiones 2.2.x, identificada en la 2.2.0). El endpoint /admin/tinymce/upload, destinado a adjuntar imágenes en correos electrónicos, carece de validación de tipo de archivo y permite la carga arbitraria de archivos maliciosos.

**Fases del pentest:**

1. Enumeración\
Mediante enumeración de virtual hosts basada en nombres, se descubrieron dos subdominios asociados a la máquina: una instancia de Gitea ([http://git.nexus.htb](http://git.nexus.htb)) y la aplicación principal ([http://billing.nexus.htb](http://billing.nexus.htb)), los cuales fueron registrados en el archivo /etc/hosts.
Tras identificar un correo electrónico válido y revisar el historial de commits del repositorio en Gitea, se encontraron credenciales expuestas dentro de un archivo .env correspondiente a la configuración de MySQL, las cuales eran reutilizadas para el acceso a la aplicación web.

2. Intrusión\
Con acceso autenticado en la aplicación web, se explotó CVE-2026-38526 para obtener una reverse shell bajo el usuario www-data. Durante la enumeración local se localizó un segundo archivo .env con credenciales de MySQL y un proceso programado en el sistema.

3. Movimiento Lateral\
Debido a la reutilización de credenciales entre servicios y usuarios del sistema, las contraseñas halladas permitieron iniciar sesión vía SSH con el usuario jones.

4. Escalada de Privilegios\
Al analizar los procesos activos desde el usuario jones, se identificó un systemd timer que ejecutaba periódicamente el script en Python /etc/gitea/template-sync.py para sincronizar repositorios plantilla hacia el directorio del usuario git.

El script presentaba una vulnerabilidad de Path Traversal al concatenar una ruta controlada por el usuario sin sanitización mediante os.path.join:


```Python
# Ruta base
stage_path = "/home/git/template-staging/jones/mi-repo"
# Ruta controlada
filepath = "../../../../root/.ssh/authorized_keys"
target = os.path.join(stage_path, filepath)
# Resultado: /home/git/template-staging/jones/mi-repo/../../../../root/.ssh/authorized_keys
```

Utilizando las credenciales de jones en Gitea, se realizó un fork del repositorio, se habilitó la opción de template y se manipuló la estructura de objetos internos de Git para incluir una ruta con secuencias de retroceso (..), logrando sobrescribir /root/.ssh/authorized_keys con una llave pública SSH controlada y acceder como root