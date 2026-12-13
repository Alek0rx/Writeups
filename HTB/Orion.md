**Dificultad**: Easy

**Vulnerabilidades:**

* CVE-2025-32432 (CraftCMS 5.6.16): Vulnerabilidad de ejecución remota de código (RCE) sin autenticación en CraftCMS, originada por una deserialización insegura y fallos en el gestor de inyección de dependencias del framework Yii/Yii2.
	* **Versiones afectadas:**
		* Craft CMS 3.x: 3.0.0 a 3.9.14
		* Craft CMS 4.x: 4.0.0 a 4.14.14
		* Craft CMS 5.x: 5.0.0 a 5.6.16

* CVE-2026-24061 (Telnet Authentication Bypass): Vulnerabilidad en telnetd que permite omitir la autenticación mediante la inyección de argumentos a través de variables de entorno negociadas antes del inicio de sesión.

**Análisis técnico del bypass en Telnet:**

El binario /bin/login admite la bandera -f para forzar el inicio de sesión sin solicitar contraseña cuando se asume que el usuario ya fue autenticado.

El protocolo Telnet permite negociar variables de entorno antes de la autenticación (habilitado con la bandera -a). En versiones vulnerables de telnetd, el valor de la variable USER se pasa sin sanitizar al construir la llamada a execv:


```bash
# Ejecución normal:
execv("/bin/login", ["login", "USER_NAME"])

# Ejecución manipulando la variable USER='-f USER_NAME':
execv("/bin/login", ["login", "-f", "USER_NAME"])
```
Al ejecutar el cliente de la siguiente manera:

```bash
USER='-f root' telnet -a
```

El servidor invoca execv("/bin/login", ["login", "-f", "root"]), provocando que /bin/login interprete -f y root como dos argumentos independientes y otorgue una sesión directa como superusuario sin solicitar credenciales.

**Fases del pentest:**

1. Intrusión\
Acceso inicial obtenido mediante la explotación de CVE-2025-32432 en la instancia de CraftCMS.

2. Escalada de Privilegios\
Elevación de privilegios a root mediante la explotación de CVE-2026-24061 en el servicio Telnet