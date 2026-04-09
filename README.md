# Actividad en Clase: Armado Web de un componente de Login en HTML y CSS

## Descripción
Este proyecto consiste en el desarrollo de una interfaz de inicio de sesión (login) utilizando HTML semántico, CSS Grid y Media Queries. El diseño divide la pantalla en dos secciones: un panel informativo y un formulario de autenticación.

---
## Objetivo
Aplicar buenas prácticas de desarrollo web, incluyendo:

- Uso de HTML semántico
- Separación de estructura y estilos (HTML & CSS)
- Diseño responsive
- Implementación de CSS Grid

## Estructura del proyecto
```bash
/Actividad en Clase-Armado Web de un componente de Login en HTML y CSS
│── index.html 
│── /css 
      └── styles.css
```
---
## Estructura HTML
Se utilizaron etiquetas semánticas para mejorar la organización del código:

- `<main>`: contenedor principal  
- `<section>`: división de panel izquierdo y derecho  
- `<article>`: contenedor del login  
- `<header>`: encabezado del formulario  
- `<footer>`: información adicional  
- `<form>`: formulario de autenticación
---
## Diseño
El diseño se construyó utilizando CSS Grid:

Se divide la pantalla en dos columnas:
- Panel izquierdo (informativo)
- Panel derecho (formulario)
```css
.login-container { 
  display: grid; 
  grid-template-columns: 1fr 1fr; 
}
```
---
## Responsive Design
Se implementaron Media Queries para adaptar el diseño a diferentes dispositivos:

Tablet/Mobile:
- Se oculta el panel izquierdo
- El formulario ocupa todo el ancho

Computador:

Se ven las dos columnas
- Azul (izquierda)
- Login (derecha)

---
## Buenas prácticas aplicadas
- HTML semántico
- Separación de responsabilidades (HTML / CSS)
- Uso de clases 
- Diseño responsive

--- 
## Cómo ejecutar el proyecto
1. Clonar o descargar el repositorio
2. Abrir la carpeta en Visual Studio Code
3. Ejecutar el archivo index.html

---
## Resultado esperado
Interfaz de login dividida en dos secciones:

- Panel izquierdo con el nombre AdminExpress y fondo azul
- Panel derecho con el formulario del login centrado
