# Mandale - API Catalog 🚀

Mandale es un cliente HTTP local, privado y rápido (estilo Postman o cURL) construido como una **Aplicación Web Progresiva (PWA)** totalmente funcional sin necesidad de conexión a internet o base de datos.

## ✨ Características Principales

- **100% Local y Privado:** Tus peticiones, historiales y catálogos nunca abandonan tu computadora. Todo se guarda en tu navegador.
- **Instalable (PWA):** Úsalo como una pestaña del navegador o instálalo como una aplicación de escritorio nativa en macOS, Windows o Linux.
- **Editor Completo de Peticiones:** Configura URL, Métodos (GET, POST, PUT, DELETE, etc.), Cabeceras (Headers) y el cuerpo de la petición (JSON, x-www-form-urlencoded, etc.).
- **Catálogos Compartibles:** Organiza tus peticiones en catálogos. Comparte tus catálogos con tu equipo simplemente exportándolos a un archivo `.json` e importándolos en otra máquina.
- **Diseño Premium:** Interfaz de usuario moderna, fluida y con un elegante modo oscuro, diseñada para la productividad.

## 🛠️ Tecnologías Utilizadas

- **React** (vía Vite)
- **Vanilla CSS** (Diseño interactivo y Glassmorphism)
- **Vite PWA Plugin** (Para funcionalidad offline e instalación nativa)
- **Local Storage / IndexedDB** (Persistencia de datos)

---

## 🚀 Guía de Instalación (Desarrollo)

Para descargar el proyecto y correrlo localmente en modo desarrollo:

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/mandale.git
   cd mandale
   ```
2. **Instala las dependencias:**
   ```bash
   npm install
   ```
3. **Inicia el servidor local:**
   ```bash
   npm run dev
   ```
4. Abre tu navegador y ve a `http://localhost:5173`.

---

## 💻 Instalación como Aplicación de Escritorio (PWA)

Una vez que tengas la aplicación corriendo (o cuando esté deployada a producción):

1. Abre `http://localhost:5173` (o la URL de producción) usando navegadores como **Google Chrome, Microsoft Edge o Safari (macOS)**.
2. Verás un icono de **"Instalar aplicación"** en la parte derecha de tu barra de búsqueda/direcciones.
3. Haz clic en **Instalar**. 
4. ¡Listo! La app ahora aparecerá en tu carpeta de Aplicaciones (o Launchpad en Mac) y podras fijarla a tu Dock o Barra de Tareas. Se ejecutará en su propia ventana sin las pestañas del navegador.

---

## 📖 Cómo Utilizar Mandale

### Crear y Enviar una Petición
1. En el panel principal, selecciona el **Método HTTP** (GET, POST, etc.) desde el menú desplegable.
2. Ingresa la **URL** del endpoint al que quieres apuntar.
3. Configura los **Params** (si es necesario).
4. Configura los **Headers** clave-valor (ej. `Authorization`, `Content-Type`).
5. (Para métodos como POST/PUT) Ve a la pestaña **Body** y escribe el JSON u otro formato de payload.
6. Presiona el botón vibrante de **Send**.
7. Examina la respuesta en el panel inferior: verás el estado HTTP, el tiempo que tardó la petición y el JSON formateado de respuesta.

### Guardar en un Catálogo
1. Luego de tener una petición configurada o exitosa, presiona el botón **"Save" (Guardar)**.
2. Podrás elegir un Catálogo existente o crear uno nuevo (ej. *API Autenticación*).
3. Dale un nombre identificativo a tu petición (ej. *Hacer Login*).

### Exportar e Importar (Compartir Catálogos)
La mejor forma de compartir tu trabajo de API en Mandale sin requerir registro ni base de datos es usando la importación/exportación de archivos:
1. En la barra lateral (Sidebar) inferior, ubica la sección **Compartir**.
2. **Exportar:** Selecciona el o los catálogos que deseas compartir y haz clic en "Exportar". Se descargará un archivo `.json` (ej. `mandale_catalogs.json`) a tu computadora.
3. **Importar:** Envíale ese archivo `.json` a tu compañero (por email, Slack, etc.). Tu compañero solo debe hacer clic en "Importar", seleccionar el archivo, ¡y los catálogos aparecerán instantáneamente en su Mandale local!

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.
