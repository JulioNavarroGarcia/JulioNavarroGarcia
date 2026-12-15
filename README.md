<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=26&duration=3000&pause=800&color=00FF9C&center=true&vCenter=true&width=720&lines=Julio+C%C3%A9sar+Navarro+Garc%C3%ADa;Pentesting+web+y+Linux;Creador+de+BypassLabs" alt="Julio César Navarro García" />

**Estudiante de Ingeniería de Ciberseguridad (UTP) · Pentesting web y Linux · Creador de BypassLabs**
<br>
*Busco prácticas preprofesionales o mi primer puesto como Pentester Junior · Perú · Remoto o presencial*

<br>

[![Portafolio](https://img.shields.io/badge/bysofto.com-0d1117?style=for-the-badge&logo=googlechrome&logoColor=00FF9C)](https://bysofto.com)
[![BypassLabs](https://img.shields.io/badge/bypasslabs.org-0d1117?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)](https://bypasslabs.org)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/cesar-navarro-sec)
[![Email](https://img.shields.io/badge/Contacto-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:wawi.pe25@gmail.com)

</div>

---

```console
┌──(wawi㉿bysoftolabs)-[~]
└─$ whoami
julio.navarro | Ingeniería de Ciberseguridad (UTP) | Perú

└─$ cat foco.txt
[+] Pentesting web                 OWASP Top 10, autenticación, sesiones, APIs
[+] Escalada de privilegios Linux  SUID, cron, capabilities, contenedores mal configurados
[+] Infraestructura                Docker, hardening de servidores Linux, redes
```

## Sobre mí

Estudiante de Ingeniería de Ciberseguridad en la UTP. Practico pentesting web y escalada de privilegios en Linux en HackTheBox, TryHackMe y PortSwigger Web Security Academy, y también en mi propio homelab.

Programo backends en Python/FastAPI y administro mis propios servidores Linux, así que entiendo cómo se configuran los sistemas que luego pruebo. Mi proyecto principal es BypassLabs, un wargame público por SSH que diseñé, desplegué y mantengo.

## Cómo trabajo

<div align="center">

| Fase | Qué hago | Herramientas |
|:---:|:---|:---|
| **01 · Reconocimiento** | Descubrir la superficie expuesta | `nmap` `ffuf` `whatweb` |
| **02 · Enumeración** | Servicios, versiones, rutas y tecnologías | `nmap NSE` `gobuster` |
| **03 · Explotación** | Fallos web, servicios expuestos, credenciales débiles | `Burp Suite` `sqlmap` `hydra` |
| **04 · Post-explotación** | Escalada de privilegios en Linux (SUID, cron, capabilities) | `linPEAS` `pspy` `GTFOBins` |
| **05 · Reporte** | Impacto, prueba reproducible y cómo corregirlo | `Markdown` `CVSS 3.1` |

</div>

## Proyectos

### [BypassLabs](https://bypasslabs.org): plataforma de wargames
> Wargame de seguridad ofensiva por SSH: enumeración, permisos, escalada de privilegios, scripting y malas configuraciones.

- 30 niveles; cada jugador entra a su propio contenedor Docker en un VPS.
- Web y API en Cloudflare Workers con base de datos Neon (Postgres); frontend en Astro.
- Hardening del host, aislamiento entre contenedores y monitoreo de la infraestructura.

### Sistema centralizado de identidad y auditoría
> Inicio de sesión único (SSO) con FastAPI y PostgreSQL: sesiones con JWT, contraseñas con Argon2 y registro de eventos de seguridad.
> Incluye rate limiting contra fuerza bruta, validación de firma y expiración de JWT, y rotación de sesión al iniciar sesión.

### Homelab
> Servidor Linux con servicios en Docker (WireGuard, Tailscale, Pi-hole, Vaultwarden, Uptime Kuma) y la red segmentada. Lo uso como laboratorio para practicar ataque y defensa.

### Formateador de documentos APA 7
> API REST en Python/FastAPI que valida y da formato APA 7 a documentos académicos.

## Herramientas

<div align="center">

**Ofensivas**

![Kali Linux](https://img.shields.io/badge/Kali_Linux-0d1117?style=flat-square&logo=kalilinux&logoColor=557C94)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-0d1117?style=flat-square&logo=burpsuite&logoColor=FF6633)
![Nmap](https://img.shields.io/badge/Nmap-0d1117?style=flat-square&logo=gnubash&logoColor=00FF9C)
![sqlmap](https://img.shields.io/badge/sqlmap-0d1117?style=flat-square&logo=databricks&logoColor=white)
![ffuf](https://img.shields.io/badge/ffuf-0d1117?style=flat-square&logo=go&logoColor=00ADD8)
![Hydra](https://img.shields.io/badge/Hydra-0d1117?style=flat-square&logo=hackaday&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-0d1117?style=flat-square&logo=wireshark&logoColor=1679A7)

**Redes y defensa**

![WireGuard](https://img.shields.io/badge/WireGuard-0d1117?style=flat-square&logo=wireguard&logoColor=88171A)
![Tailscale](https://img.shields.io/badge/Tailscale-0d1117?style=flat-square&logo=tailscale&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-0d1117?style=flat-square&logo=pi-hole&logoColor=96060C)

**Infraestructura y desarrollo**

[![Stack](https://skillicons.dev/icons?i=linux,kali,docker,bash,nginx,cloudflare,python,fastapi,postgres,astro,ts,git&theme=dark)](https://skillicons.dev)

</div>

## Formación y práctica

| Estado | |
|:---|:---|
| En curso | Ingeniería de Ciberseguridad, Universidad Tecnológica del Perú (UTP) |
| Próxima meta | **eJPT** (eLearnSecurity Junior Penetration Tester) |
| Práctica | HackTheBox · TryHackMe · PortSwigger Web Security Academy |

## Actividad

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=JulioNavarroGarcia&bg_color=0d1117&color=c9d1d9&line=00FF9C&point=ffffff&area=true&area_color=00FF9C&hide_border=true" width="100%" alt="Gráfico de actividad" />
</div>

---

<div align="center">

<sub>Todas mis pruebas son en entornos propios o con autorización · Busco prácticas o un puesto de Pentester Junior · <a href="mailto:wawi.pe25@gmail.com">Escríbeme</a></sub>

</div>
