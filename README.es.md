<p align="center"><sub><a href="README.md">English</a> · <b>Español</b></sub></p>

<p align="center">
  <img src="icon.png" width="128" height="128" alt="Icono de la app wippey">
</p>

<h1 align="center">wippey</h1>

<p align="center"><b>Un modo de limpieza para tu Mac.</b><br>
Limpia la pantalla, el teclado y el trackpad sin hacer clic ni escribir nada por accidente.</p>

<p align="center">
  <a href="https://github.com/rinconello/wippey-releases/releases/latest/download/wippey.dmg"><b>⬇️ Descargar wippey</b></a>
  &nbsp;·&nbsp;
  <a href="https://buy.polar.sh/polar_cl_gAmubJvNBKRfg1op2bp6yzMG4uUR1xIAco6G80aPfd1"><b>🔑 Obtener una licencia</b></a>
  &nbsp;·&nbsp;
  <a href="https://polar.sh/rinconello/portal">Recuperar tu licencia</a>
</p>

<p align="center"><sub>Requiere macOS 15 Sequoia o posterior · Apple silicon e Intel</sub></p>

---

## Instalación

1. **Descarga** [`wippey.dmg`](https://github.com/rinconello/wippey-releases/releases/latest/download/wippey.dmg) (siempre la versión más reciente).
2. **Abre** el DMG y **arrastra wippey a Aplicaciones**.
3. **Abre wippey** desde tu carpeta Aplicaciones.

### La primera vez: "Apple no pudo verificar wippey"

wippey todavía no está notarizada por Apple (eso requiere una membresía de desarrollador de pago; las ventas de wippey la están financiando). Mientras tanto, macOS te pide confirmación la primera vez que la abres. Haz **una** de estas opciones, una sola vez:

**Opción A: Ajustes del Sistema (sin Terminal)**

1. Intenta abrir wippey y cierra el aviso.
2. Abre **Ajustes del Sistema → Privacidad y seguridad**.
3. Desplázate hacia abajo hasta el mensaje sobre wippey y haz clic en **Abrir igualmente**.
4. Introduce la contraseña de tu Mac y haz clic en **Abrir**.

**Opción B: Terminal**

Abre **Terminal** (busca "Terminal" en Spotlight), pega esto y pulsa Retorno:

```bash
xattr -dr com.apple.quarantine /Applications/wippey.app
```

Después abre wippey con normalidad. Esto solo quita a wippey la marca de "descargado de internet"; no cambia ningún ajuste de tu Mac.

## Activación

wippey te pide tu **clave de licencia** la primera vez que se abre. La encontrarás en la página de confirmación del pedido, en tu correo y en tu [portal de cliente](https://polar.sh/rinconello/portal).

wippey también necesita el permiso de **Accesibilidad** para poder pausar brevemente tu teclado y trackpad mientras limpias. Tus pulsaciones nunca se registran ni se guardan.

## Actualizaciones

wippey busca nuevas versiones por sí sola. Cuando haya una, haz clic en **Actualizar ahora** dentro de la app: se descarga, se instala y se reinicia sola. No tendrás que repetir los pasos de arriba.

Todas las versiones están en la página de [Releases](https://github.com/rinconello/wippey-releases/releases).

## ¿Necesitas ayuda?

- **¿Perdiste tu clave o cambias de Mac?** Usa tu [portal de cliente](https://polar.sh/rinconello/portal). En wippey, ve primero a Ajustes → Licencia → **Desactivar** en el Mac anterior.
- **¿Preguntas o problemas?** [rinconello.com](https://rinconello.com)

---

<p align="center"><sub>Un solo pago. Acceso de por vida. Hecho por <a href="https://rinconello.com">rinconello</a>.</sub></p>
