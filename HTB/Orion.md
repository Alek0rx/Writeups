* Dificultad: EasyPeasy
#### Vulnerabilidades

* **CVE-2025-32432 (CraftCMS-5.6.16)**
	Es una vulnerabilidad en el gestor de contenido CraftCMS que permite RCE sin autenticación debido a una **deserealización insegura** y **problemas con el gestor de inyección de dependencias** (framework Yii/Yii2).
	[Más información](https://sensepost.com/blog/2025/investigating-an-in-the-wild-campaign-using-rce-in-craftcms/)
	**Versiones afectadas**
	- Craft CMS 3.x: Desde la versión 3.0.0 hasta la 3.9.14.
	- Craft CMS 4.x: Desde la versión 4.0.0 hasta la 4.14.14.
	- Craft CMS 5.x: Desde la versión 5.0.0 hasta la 5.6.16.
	
* **CVE-2026-24061 (Telnet Auth Bypass)**
	Esta vulnerabilidad me llamó bastante la atención porque es reciente, es sobre un protocolo que no se debería usar y el exploit es ridículamente sencillo. La dificultad es similar al de ProFTPD 1.3.3c. Básicamente permite bypasear la autenticación de telnet mediante la negociación de variables de entorno.
	[CVE-2026-24061-OffSec](https://www.offsec.com/blog/cve-2026-24061/)
 
**Análisis Detallado del Bypass de Telnet**
1. `/bin/login -f`. Este binario es el estándar de inicio de sesión en entornos Linux/Unix y la bandera utilizada permite forzar el inicio de sesión sin contraseña, cuando el usuario ya ha sido autenticado previamente. 
2. Telnet permite negociar variables de entorno antes de la autenticación (con la bandera `-a`, se habilita la autenticación automática), en las versiones vulnerables de `telnetd`, se puede enviar la variable `USER` y el programa construye el comando para realizar el proceso de login, de la siguiente manera:

```bash
# Normal:
execv("/bin/login", ["login", "USER_NAME"])
# Al no realizar sanitización y enviar USER='-f USER_NAME'
execv("/bin/login", ["login","-f", "USER_NAME"])
```

Entonces, con esto:
```bash
USER='-f root' telnet -a 
execv("/bin/login", ["login","-f", "root"])
```

Al ejecutar el comando de esa forma, `/bin/login` no interpreta `-f root` como un nombre de usuario extraño. Lo interpreta como **dos argumentos separados**: la bandera `-f` (saltarse la autenticación) y el nombre de usuario `root`.



**Fases del Pentest:**
Ya me aburrí de escribir, pero en esencia, las dos vulnerabilidades me permitieron resolver el lab.

1. **Intrusión**
La intrusión se dió mediante el CVE-2025-32432

2. **Escalada de Privilegios**
La escalada se dió mediante el CVE-2026-24061