# Portal Académico

Prototipo de interfaz académica universitaria. Archivo único `index.html` con HTML, CSS y JavaScript integrados.

---

## Credenciales de acceso

| Campo    | Valor              |
|----------|--------------------|
| Usuario  | `laura.sanchez-e`  |
| Contraseña | `Malaja191602$`  |

---

## Ejecutar localmente

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador (Chrome, Firefox, Edge, Safari).
3. No requiere servidor ni dependencias externas.

---

## Estructura del proyecto

```
/
└── index.html   ← Archivo único con toda la aplicación
└── README.md    ← Este archivo
```

---

## Desplegar en Netlify (enlace HTTPS gratuito)

### Opción A — Arrastrar y soltar (más rápido, sin cuenta de GitHub)

1. Ve a **[netlify.com](https://netlify.com)** y crea una cuenta gratuita.
2. En el panel principal, busca el recuadro **"Deploy manually"** o **"Sites"** → **"Add new site"** → **"Deploy manually"**.
3. Arrastra la carpeta del proyecto (o solo el archivo `index.html`) al área indicada.
4. Netlify genera automáticamente un enlace HTTPS del tipo:  
   `https://nombre-aleatorio.netlify.app`
5. Comparte ese enlace con quien necesites.

### Opción B — Desde GitHub

1. Sube el proyecto a un repositorio en [github.com](https://github.com).
2. Ve a [netlify.com](https://netlify.com) → **"Add new site"** → **"Import an existing project"**.
3. Conecta tu cuenta de GitHub y selecciona el repositorio.
4. Configura:
   - **Build command**: *(dejar vacío)*
   - **Publish directory**: `.` (punto, la raíz)
5. Haz clic en **"Deploy site"**.
6. Obtendrás un enlace HTTPS público y compartible.

---

## Desplegar en Vercel (alternativa)

1. Ve a **[vercel.com](https://vercel.com)** y crea una cuenta gratuita.
2. Haz clic en **"Add New Project"** → **"Import Git Repository"**, o usa el botón **"Deploy"** arrastrando archivos.
3. Si usas GitHub: conecta el repositorio, deja la configuración por defecto y haz clic en **"Deploy"**.
4. Obtendrás un enlace del tipo `https://nombre-proyecto.vercel.app`.

---

## Compatibilidad

- Computadores: Chrome, Firefox, Edge, Safari
- Celulares y tablets: diseño responsive, funciona en cualquier dispositivo
- No requiere conexión a sistemas externos ni bases de datos
