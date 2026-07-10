# Portafolio — Camila Paz Beluzán Fonseca

Portafolio web de una página para **Camila Paz Beluzán Fonseca**, Ingeniera en Química Industrial
(análisis fisicoquímico, control de calidad y espectrofotometría UV-Visible).

## Estructura

```
portafolio-camila/
├── index.html          # Sitio completo (HTML + CSS + JS en un solo archivo)
├── assets/
│   └── camila.png      # Fotografía de perfil
└── README.md
```

No requiere instalación ni dependencias: es HTML estático. Para verlo en local, abre
`index.html` en cualquier navegador.

## Subir a GitHub

```bash
cd portafolio-camila
git init
git add .
git commit -m "Portafolio profesional - Camila Beluzán"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/portafolio-camila.git
git push -u origin main
```

Reemplaza `TU_USUARIO` por tu nombre de usuario de GitHub. Primero crea el repositorio
vacío en https://github.com/new (sin README, para evitar conflictos).

## Publicarlo gratis con GitHub Pages

1. En el repositorio, entra a **Settings → Pages**.
2. En **Source**, elige la rama `main` y la carpeta `/root`.
3. Guarda. En unos minutos el sitio quedará disponible en:
   `https://TU_USUARIO.github.io/portafolio-camila/`

## Personalizar

- **Contenido:** todo el texto está en `index.html`, en español y ordenado por secciones
  (perfil, experiencia, capacidades, formación, contacto).
- **Foto:** reemplaza `assets/camila.png` manteniendo el mismo nombre.
- **Color de acento:** edita las variables `--accent` y `--accent-2` al inicio del `<style>`.
