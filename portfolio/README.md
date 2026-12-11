# Portafolio en PDF

Versión en PDF del portafolio para adjuntar en ofertas de empleo. El contenido sigue a `data.json`; si cambias proyectos o certificados allí, actualiza también `portfolio.tex`.

Compilar con XeLaTeX (usa la fuente Lato si está instalada, si no Latin Modern Sans):

```
xelatex portfolio.tex
xelatex portfolio.tex
```

La segunda pasada hace falta para el número total de páginas del pie.
