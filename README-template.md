# 🧩 Proyecto: Componente QR Code

Este proyecto consiste en el desarrollo de un **componente de Código QR** utilizando **Astro** y **Tailwind CSS**.  
El objetivo es aplicar los conocimientos sobre **componentes**, **maquetación**, **estilos responsivos** y **utilidades CSS** para construir un diseño limpio, moderno y adaptable a diferentes dispositivos.

---

## 📖 Descripción general

### 🧩 Vista previa del proyecto
Agrega aquí una **captura de pantalla** del resultado final de tu componente.  
> Puedes usar la herramienta de captura del navegador o cualquier software de tu preferencia.

![Vista previa del componente](./Captura de pantalla 2025-10-08 184829.png)

---

### 🔗 Enlaces del proyecto

- **Repositorio en GitHub:** [Agregahttps://github.com/DuriChaska/QR-CODE](https://github.com/DuriChaska/QR-CODE)
- **Sitio desplegado (opcional):** [Agrega aquí la URL del proyecto desplegado, si usaste Vercel o Netlify](https://)

---

## 🧠 Proceso de desarrollo

### 🛠️ Tecnologías utilizadas
Lista las herramientas y tecnologías que utilizaste en el proyecto. Por ejemplo:

- [Astro](https://astro.build)
- [Tailwind CSS](https://tailwindcss.com/)
- HTML5 semántico
- Diseño responsivo (Mobile-first)
- Componentes reutilizables

---

### 💡 Lo que aprendí
Al ser un proyecto pequeño, me sirvió para reforzar los conceptos más importantes del diseño de layout con Tailwind CSS. Lo clave fue asegurar que el componente quedara perfectamente centrado y que los estilos fueran idénticos al diseño (pixel-perfect).

Centrado Robusto: Consolidé el uso de Flexbox en el Layout principal para centrar la tarjeta, independientemente del tamaño de la pantalla:

Estilismo Detallado: Practiqué la aplicación precisa de clases para lograr el look and feel, especialmente creando el marco azul del código QR:


<div class="bg-blue-600 p-4 rounded-xl">
    <img src="./image-qr-code.png" alt="QR Code" class="w-full rounded-lg" />
</div>

---

### 🚀 Áreas de mejora

Aunque el proyecto es simple, tengo áreas para seguir practicando en el futuro:

Semántica y Accesibilidad: Revisar la estructura HTML para mejorar la semántica y validar el contraste de color para garantizar una mejor accesibilidad (A11y).

Tailwind Config: Implementar el archivo tailwind.config.cjs para definir los colores exactos del diseño (gris y azul de fondo) como variables personalizadas en lugar de usar hardcoded hexadecimals.

Optimización: Usar el inspector para ver si puedo reducir el número de divs sin perder la estructura visual. 

---

### 📚 Recursos útiles

Documentación oficial de Tailwind CSS: Referencia obligada para todas las clases de espaciado, tipografía y sombras.

Frontend Mentor Community: Utilicé la guía de estilos para asegurar que los paddings y margins fueran los correctos.

MDN Web Docs: Recurrí a esta documentación para verificar las mejores prácticas de las etiquetas de imagen (<img>).

---

### 👩‍💻 Autor

- **Nombre completo: Kim Du Ri Carrillo Chávez
- **Carrera: ITIC
- **Grupo: TC1
- **Correo institucional:23150326@aguascalientes.tecnm.mx

---

### ✨ Reflexión final

Lo más fácil fue la maquetación inicial y el centrado, ya que las utilidades de Tailwind son muy rápidas para esto. Lo más difícil (o lo que más tiempo me llevó) fue el ajuste fino del padding y el tamaño de fuente para que el diseño fuera 100% fiel al mockup.

Disfruté aplicar la metodología de componentes de Astro. En futuros proyectos, aplicaré esta misma estrategia de componentización modular y me centraré más en la accesibilidad del texto.