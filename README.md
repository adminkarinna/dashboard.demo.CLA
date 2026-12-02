# CL Automoviles — Dashboard Inventario y Ventas

Dashboard completo para CL Automoviles, Santiago, Chile.
Misma identidad que la web: Navy #112250, Sapphire #3B507D, Taupe #BEB7A7, Champagne #E7E2CE, Ivory #F5F4F0. Solo tipografía **Manrope**. Bloques burbuja radio 13-16px.

## Qué incluye

- **7 secciones:** Resumen, Inventario, Ventas, Clientes / Leads, Consignación, Financiamiento (Simulador), Configuración
- **42 autos precargados** con precio, año, km, estado, días en stock, foto. 6 destacados: Audi R8 V8 2010, Mercedes GLC 43 AMG Coupé 2025, BMW M340i 2026, Jeep Wrangler Rubicon 2024, Jeep Grand Cherokee Laredo 2018, Hyundai i20 2020.
- **Inventario:** Buscar, filtrar por estado / precio, ordenar, agregar / editar / duplicar / marcar vendido / eliminar. Exportar CSV. Guardado en localStorage (`cl_cars_v1`).
- **Ventas:** KPIs año, embudo, ventas recientes, margen 12%.
- **Clientes:** Leads, plantillas WhatsApp, base +10.000 (Servicio 2).
- **Consignación:** 6 autos, comisión 5,5%.
- **Financiamiento — Simulador:** Tasa 1,59% mensual, 12-48 cuotas, pie mínimo 20% (2016+) / 50% (2013-2015), descuento -$500.000 al financiar, financieras Autofin / Global / Santander Consumer, seguros SURA / BCI.
- **Configuración:** Datos automotora, variables del simulador, prompt maestro del dashboard y cómo cambiar los 6 destacados.

## Cómo subir a GitHub (3 minutos)

### Opción A — Desde la web de GitHub
1. Crea un repo nuevo, por ejemplo `cl-automoviles-dashboard` (Public).
2. Sube toda esta carpeta (arrastra `index.html`, `README.md`, `.gitignore`, `vercel.json`).
3. Ve a Settings → Pages → Deploy from branch → `main` / `/ (root)` → Save.
4. Tu link queda: `https://TU-USUARIO.github.io/cl-automoviles-dashboard/`

### Opción B — Desde VS Code + Kilo Code
```bash
git init
git add .
git commit -m "Dashboard CL Automoviles v1 - 42 autos"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/cl-automoviles-dashboard.git
git push -u origin main
```

### Opción C — Vercel (recomendado, mismo que la web)
1. Sube el repo a GitHub.
2. En vercel.com → New Project → Importa el repo.
3. Framework: Other / Static. No hay build. Deploy.
4. Listo. Cada push a `main` redeploya solo.

## Archivos
- `index.html` — Todo el dashboard en un solo archivo, sin backend, sin build.
- `vercel.json` — Config para Vercel.
- `.gitignore` — Ignora archivos del sistema.
- `assets/` — Carpeta lista si quieres agregar logos / fotos locales después.

## Notas
- Las fotos usan Unsplash por link. Si quieres fotos reales de Instagram, reemplaza la URL en Inventario → Editar → Imagen.
- Los datos se guardan en el navegador. Para multi-usuario / base real, conecta luego a Google Sheets / Supabase.
- No incluye chatbot. El chatbot se cobra por separado y se presenta en 2 opciones después del stack (ver Propuesta Comercial).

---
IMPACTA DIGITAL × CL Automoviles — Diciembre 2026
