# Reporte de Gastos - N56RR

Aplicación web de un solo archivo (HTML + CSS + JavaScript, sin dependencias) para capturar gastos de viaje y generar un reporte de una página listo para imprimir o guardar como PDF.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público, o privado si tu plan lo permite para Pages).
2. Sube `index.html`, `README.md` y `.nojekyll` a la raíz del repositorio.
3. Ve a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
5. Espera un minuto. La app quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Uso

- **Captura:** indica viaje y fechas, usuario, horas voladas y enlace a la carpeta de comprobantes; agrega los gastos.
- **Datos Bancarios / de Depósito:** se guardan una sola vez en el navegador (`localStorage`) y se reutilizan en cada reporte.
- **Factura:** vista previa del reporte. Usa **Imprimir / Guardar PDF** y elige "Guardar como PDF".
- **Nuevo Reporte / Limpiar:** borra viaje y gastos; conserva los datos bancarios.

Los datos del viaje y los gastos no se guardan al cerrar la página. Imprime o guarda el PDF antes de salir.
