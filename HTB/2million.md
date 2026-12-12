* Dificultad: EasyPeasy

Esta máquina corresponde a la aplicación web de HTB. Con esta máquina aprendí a manipular APIs y resultó entretenido. Ahora bien, por mi propia cuenta logré la intrusión. La escalada de privilegios la obtuve al ejecutar un PoC de un CVE que no recuerdo jaja, pero está relacionado con el FUSE. Esto lo analizaré luego.

CVE-2023-0386 OverlayFS
CVE-2023-4911

FUSE (File System in User Space)

1. Create a FUSE (File System in User Space) file system. This virtual file system is backed by a piece of code making it appear as if it contains a single binary that is owned by root (UID 0) and has the SUID bit set. This step requires FUSE, as we do not have the permissions to `chmod root:root` and `chmod +s` on the real file system (which, as explained in [a previous section](https://securitylabs.datadoghq.com/articles/overlayfs-cve-2023-0386/#the-suid-bit), requires the user to be root).
2. Enter a new "user" and "mount" namespace using the `unshare` system call. The sole purpose of this step is to allow us to use `mount` in the next step to create our overlay file system (which normally requires the user to be root).
3. Create a new OverlayFS mount, with:

- as the "lower" directory, the FUSE file system created in step 1
- as the "upper" directory, a world-writable directory such as `/tmp`.

4. Trigger a copy of our SUID binary from the overlay file system to the "upper" directory—for instance, by running `touch` on it. The kernel will:

- catch the file change on the overlay file system
- read the malicious binary from our FUSE file system
- consider that it has the SUID bit set and is owned by root (UID 0), since our FUSE file system tells it so
- **write the file with the same properties** to the "upper" directory, in our case `/tmp`.

At this point, we are left with a SUID binary owned by root in /tmp—all we need to do is exit the user namespace created in step 2 and execute the binary, allowing us to escalate to super admin privileges.