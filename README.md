# Agente de formularios con Claude y Chrome

Una forma simple de dejar de llenar formularios web a mano: Claude Code abre el navegador, llena cada campo con tus datos y **se detiene antes de enviar**. Tú revisas y tú presionas Enviar.

La IA es la herramienta. El criterio es tuyo.

![Formulario de demostración llenado por el agente](demo/formulario-lleno.png)

## Qué necesitas
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) instalado.
- Google Chrome.
- Node.js (para `npx`).

## Instalación (2 minutos, una vez)
En la terminal:
```
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest --no-usage-statistics
```
Reinicia Claude Code. Esto conecta [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp), la herramienta de código abierto del equipo de Chrome.

## Pruébalo con el formulario de demostración
1. Descarga este repositorio y abre `demo/formulario-demo.html` en Chrome (datos ficticios, no es un portal real).
2. En Claude Code, pega este pedido:
   > Abre el archivo demo/formulario-demo.html en Chrome y llénalo con los datos de demo/datos-prueba.md. NO presiones Enviar: avísame cuando esté listo para revisarlo.
3. Revisa cada campo. Si todo está bien, presiona Enviar tú.

## 3 usos reales para empezar
1. **Comprobantes:** "Abre [portal], busca el pago del [fecha], toma una captura donde se vea el monto y guárdala en [carpeta]."
2. **Reportes:** "Entra a [sistema], descarga el reporte de [rango] en CSV y dime cuántas líneas tiene."
3. **Formularios y renovaciones:** "Llena el formulario de [portal] con estos datos. NO presiones Enviar."

## Reglas que no se negocian
- Tú inicias sesión en cada portal. Nunca escribas contraseñas ni códigos 2FA en el chat.
- Claude llena y lee. Una persona revisa y presiona Enviar o Pagar.
- Si un portal bloquea la automatización, se hace a mano.
- Usa datos reales solo en tu computadora y en tus carpetas de trabajo.

## Autora
Aida Bermúdez · ingeniera, construyo sistemas con IA y Odoo · Instagram [@aurenza.aida](https://www.instagram.com/aurenza.aida/)

Licencia MIT.
