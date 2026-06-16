# OutsFlow — Demo de automatización (Outsourcers de Colombia)

Sitio estático de una sola página. No necesita compilación ni dependencias.

## Contenido
- `index.html` — la demo completa (esquema + flujos clickeables estilo n8n).
- `vercel.json` — configuración mínima para Vercel (opcional).

## Cómo publicarlo en Vercel

### Opción A — Arrastrar y soltar (lo más rápido)
1. Entra a https://vercel.com e inicia sesión.
2. Crea un proyecto nuevo y arrastra esta carpeta completa (`outsflow-demo`) a la zona de carga,
   o usa "Deploy" subiendo la carpeta.
3. Vercel detecta que es un sitio estático y publica `index.html` en la raíz.

### Opción B — Con la CLI de Vercel
```bash
npm i -g vercel
cd outsflow-demo
vercel
```
Sigue las preguntas (acepta los valores por defecto). Para publicar en producción: `vercel --prod`.

### Opción C — Desde GitHub
1. Sube esta carpeta a un repositorio en GitHub.
2. En Vercel: "Add New… → Project" e importa el repositorio.
3. Framework Preset: **Other** (sitio estático). Deja vacíos los comandos de build.
4. Deploy.

## Nota
El sitio funciona también abriendo `index.html` directamente en el navegador,
sin necesidad de servidor (ideal para presentarlo sin internet).
