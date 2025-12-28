# 🔗 Show Links

Landing page estilo "link in bio" creada con Astro, perfecta para centralizar todos tus enlaces en un solo lugar.

## ✨ Características

- 🎨 Diseño moderno y atractivo inspirado en Los Ciclos de Marha
- 🌿 Paleta de colores naturales (verdes, tierras, coral)
- 📱 Completamente responsive
- ⚡ Súper rápido gracias a Astro
- 🎭 Animaciones suaves y elegantes
- ♿ Accesible y semántico

## 🚀 Inicio Rápido

### Requisitos previos
- Node.js 18+ instalado

### Instalación

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Construir para producción
npm run build

# Vista previa de la build
npm run preview
```

## 📂 Estructura del Proyecto

```
/
├── public/
│   └── favicon. svg
├── src/
│   ├── components/
│   │   ├── ProfileHeader.astro    # Cabecera con foto y bio
│   │   ├── LinkButton.astro       # Botón de link individual
│   │   └── SocialLinks.astro      # Links de redes sociales
│   ├── layouts/
│   │   └── Layout.astro           # Layout principal
│   └── pages/
│       └── index.astro            # Página principal
├── astro.config.mjs
├── tailwind.config.mjs
└── package.json
```

## 🎨 Personalización

### Datos del Perfil

Edita `src/pages/index.astro` y modifica el objeto `profileData`:

```javascript
const profileData = {
  name: 'Tu Nombre',
  bio: 'Tu biografía aquí',
  imageUrl: 'URL de tu foto',
};
```

### Links

Modifica el array `links` con tus propios enlaces:

```javascript
const links = [
  { href: 'https://tu-url.com', title: 'Título del Link', icon: '🔥' },
  // ... más links
];
```

### Redes Sociales

Actualiza el array `socials` con tus perfiles:

```javascript
const socials = [
  { name:  'Instagram', url: 'https://instagram.com/tu-usuario', icon: '📷' },
  // ... más redes
];
```

### Colores

Los colores están definidos en `tailwind.config.mjs`. Puedes personalizarlos modificando la sección `colors` en `theme.extend`.

## 🌐 Despliegue

Este proyecto se puede desplegar fácilmente en: 

- [Vercel](https://vercel.com/)
- [Netlify](https://netlify.com/)
- [Cloudflare Pages](https://pages.cloudflare.com/)
- [GitHub Pages](https://pages.github.com/)

### Despliegue en Vercel

```bash
npm i -g vercel
vercel
```

### Despliegue en Netlify

```bash
npm run build
# Sube la carpeta dist/ a Netlify
```

## 📖 Documentación

- [Astro Documentation](https://docs.astro.build)
- [Tailwind CSS](https://tailwindcss.com)

## 📝 Licencia

MIT

---

Hecho con 💚 usando [Astro](https://astro.build)