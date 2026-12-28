# Prueba: entrar con Google desde el ícono

Página descartable. Mide si una web app instalada en la pantalla de inicio de un
teléfono puede entrar con Google (permiso `drive.file`), escribir y leer una
planilla, elegir una que ya existía y renovar el permiso sin pedir la contraseña.

Es la condición para que [finanzas-v6](https://github.com/martinlleral/finanzas-v6)
hable directo con Google Sheets, sin Apps Script. Cuando la prueba dé su
resultado, este repo se archiva.

El ID de cliente y la clave de API que están en la página no son secretos: en una
web viajan siempre al navegador, y Google los acepta solo desde este sitio.
