# Portafolio — Juan David Tulande Gutiérrez

Portafolio web estático, bilingüe (**EN / ES**) y con modo **oscuro / claro**, diseñado de acuerdo con tu CV de **Data Analyst** y alimentado con las métricas reales de tus tres proyectos del **Diplomado en Machine Learning y Data Science (Universidad Nacional de Colombia)**.

## Archivos incluidos
- `index.html` — Estructura principal (Hero, KPIs, Experiencia en Claro Insurance, Proyectos filtrables, Habilidades, Formación, Contacto y modal de casos de estudio).
- `styles.css` — Diseño responsivo y moderno con tipografía `Inter` + `JetBrains Mono` y soporte para impresión (`Ctrl + P`).
- `app.js` — Cambio de idioma EN/ES, tema oscuro/claro, filtros por categoría, modales con el detalle técnico de cada proyecto y botón para copiar correo.

## Cómo abrirlo localmente
Simplemente haz doble clic en `index.html` o ábrelo en tu navegador.

## Cómo publicarlo gratis en GitHub Pages
1. Crea un repositorio en GitHub (por ejemplo, `portafolio` o `<tu-usuario>.github.io`).
2. Sube los archivos `index.html`, `styles.css` y `app.js`.
3. Ve a **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / root)**.
4. En ~1 minuto tendrás tu URL pública para agregar a tu CV y LinkedIn.

## Próximos ajustes recomendados
- Agrega tu enlace de **GitHub** cuando subas los notebooks limpios (sin archivos de credenciales).
- Si quieres enlazar cada caso de estudio a su repositorio o presentación, puedes añadir botones `GitHub ↗` dentro de cada tarjeta o modal en `index.html` / `app.js`.
- Agrega capturas de tus mejores gráficos (mapas coropléticos RIPS, curvas ROC/deciles de Diabetes y demanda horaria de NYC TLC) para hacer aún más visual cada modal.
