# Instalación del perfil javimoli5

1. Crea un repositorio **público** llamado exactamente `javimoli5`.
2. Descarga y descomprime este paquete.
3. Sube `README.md`, la carpeta `assets/` y la carpeta `.github/` a la raíz del repositorio.
4. En GitHub, abre **Actions** y habilita los workflows si te lo solicita.
5. Ejecuta una vez **Generate contribution snake** desde Actions. El workflow publicará los SVG en la rama `output`.

## Activar la serpiente en el README (opcional)

Cuando exista la rama `output`, añade esto donde quieras mostrar la animación:

```html
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/javimoli5/javimoli5/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/javimoli5/javimoli5/output/github-contribution-grid-snake.svg">
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/javimoli5/javimoli5/output/github-contribution-grid-snake.svg">
  </picture>
</p>
```

## Personalización recomendada

- La foto se carga automáticamente desde `https://github.com/javimoli5.png`. Cambia tu avatar en GitHub para actualizarla.
- El banner está en `assets/banner.svg`; puedes editar textos y colores.
- Los proyectos aparecen como una selección de trabajos en preparación. Sustituye la tabla por enlaces reales cuando publiques cada repositorio.
- Revisa que el enlace de LinkedIn siga siendo el correcto antes de publicar.
- Las tarjetas de estadísticas dependen de servicios externos (GitHub Readme Stats y Streak Stats); si alguno deja de responder, elimina o sustituye esa tarjeta.
