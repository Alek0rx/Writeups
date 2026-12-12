**What I learned from this machine?**
* **Vhost enumeration**. Consiste en enumerar subdominios empleando fuerza bruta sobre virtual hosting name based. Recuerda que bajo este enfoque, se prueba subdominios utilizando el header HOST del protocolo HTTP.
* **Systemd timers Services**. Son similares a las tareas cron, pero ofrecen funcionalidades modernas. En esencia, se configuran dos cosas: un timer y un service.
* **Gitea**. Es una plataforma basada en Git que permite gestionar código de forma privada en forma local o en la nube. Es una plataforma de hosting de repositorios. Es similar a Github, pero de código abierto y totalmente gratuito. Está escrito en Go.
* Un **template repository** es aquel tipo de repositorio que se puede utilizar como base para crear nuevos repositorios, conservando su estructura de archivos y carpetas.

**Dificultad:** Easy según HTB, pero fue difícil para mí (debido al desconocimiento)

**Vulnerabilidades:**
* **CVE-2026-38526**
	Esta vulnerabilidad se encontró en el gestor de contendio Krayin en la versión 2.2.0. Investigando encontré que afecta al grupo de versiones **2.2.x**. 
	Básicamente, consiste en un **RCE** con una sesión válida en el endpoint `/admin/tinymce/upload`. La  aplicación web utilizaba esta ruta para anexar imágenes al momento de enviar un mensaje de email. Sin embargo, el endpoint como tal permite la subida de cualquier tipo de archivo, quizá hubo una configuración errónea o no se implementaron mecanismos de verificación.

Fases del pentest:
1. **Enumeración**
No suele ser común, pero en este caso hablo de la enumeración debido a que no fue el proceso común. En esta máquina aprendí a **descubrir subdominios mediante virtual hosting del tipo name based**. Sencillamente, me encantó. 

En este casó descubrí dos subdominios, uno era de gitea (`http://git.nexus.htb`) y otro la aplicación como tal (`http://billing.nexus.htb`).
*También fue la primera vez que añadí subdominios en el /etc/hosts*.

No recuerdo dónde lo encontré, pero también di con un email.
En el subdomonio de gitea, pude acceder al historial de versiones del repositorio de la aplicación web. En el primero, de los únicos dos commits existentes, encontré las credenciales que permitían el ingreso a la aplicación web. *Como bien recordarás don Josuesillo, realmente las credenciales se encontraron en el archivo `.env` y correspondían a la configuración de mysql, solo que dichas credenciales fueron reutilizadas para la aplicación.*

2. **Intrusión**
La intrusión se efectuó mediante la ejecución de una reverse shell aprovechándose de **CVE-2026-38526**. Como es común en aplicaciones web, el usuario resultante fue `www-data`. Con este usuario se pudo realizar la enumeración básica, pero no se obtuvieron grandes cosas más que las credenciales de *mysql* en un arhcivo `.env` (diferente al anterior) y un proceso al cuál no le presté mucha atención. Con estas credenciales accedí al servicio respectivo y no encontré nada relevante.

3. **Movimiento Lateral**
Algo que me está empezando a aburrir y que creo que es típico de esta dificultad, es que las credenciales son reutilizadas varias veces. Las credenciales que encontré en la etapa anterior me permitieron loguearme por ssh con el usuario `jones`. 

4. **Escalada de Privilegios**
Desde este usuario realicé otra enumeración y decidí explorar el proceso que resultó siendo un **systemd timer**. Debo admitir que las preguntas de HTB me guiaron bastante, porque sino iba a destinar otra hora más buscando algún punto de ataque. 
Este timer service se encargaba de sincronizar el repositorio de la aplicación en uno de los directorios del usuario `git` (sip, otro usuario más). Lo hacía mediante un script en python, `/etc/gitea/template-sync.py`. 

Este script tiene un punto vulnerable que permitió la escalada de privilegios. En alguna parte del código, se tomaba como base una ruta y se le concatenaba otra, la cual era un parámetro que se podía controlar y no tenía sanitización alguna.

```python
# ruta base
stage_path = "/home/git/template-staging/jones/mi-repo"
# ruta controlada
filepath = "../../../../root/.ssh/authorized_keys"
target = os.path.join(stage_path, filepath)
# /home/git/template-staging/user/repo/../../../../../root/.ssh/authorized_keys
```
*La función `os.path.join` se encarga de incluir el signo "/" cuando se da la concatenación*

Como la función `os.path.join`respeta la estructura de árbol dentro del file system, se pudo efectuar un path traversal e incluir la llave pública ssh del usuario `jones`.

Ahora bien, conviene explicar el cómo se subió la llave pública. Y es que el script procesaba únicamente los repositorios que tenían habilitado la opción `template`.
Con las credenciales que encontré, (email y contraseña), inicié sesión en Gitea como el usuario `jones`y cree un fork del repositorio de la aplicación, lo configuré como template y cree la estructura de archivos `../../../../root/.ssh/authorized_keys`.

Normalmente, git no permite crear un directorio llamado ".."

==Me hace falta analizar el bypass de esta restricción, esto consiste en usar el modelo de objetos internos de Git.==