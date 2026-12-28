💼 Gestor de Presupuesto y Tickets (PWA)

Aplicación web progresiva (PWA) diseñada para gestionar tu dinero base, ingresos, beneficios y gastos diarios por categorías, permitiendo adjuntar fotos o archivos PDF de tus tickets y exportar informes detallados listos para imprimir o guardar.

🔗 Demo en vivo: https://itsdaniii18-del.github.io/gestor-de-bolsillo/

✨ Características principales

🔄 Sincronización multidispositivo en tiempo real: Inicia sesión simultáneamente en tu móvil, tablet y ordenador usando tu Nombre, Apellidos y PIN/contraseña personal. Cualquier movimiento registrado aparece al instante en todos tus equipos.

🔒 Privacidad por usuario y múltiples cuentas personales: Cada usuario accede y visualiza únicamente las cuentas asociadas a su propio nombre y clave (cifrada mediante SHA-256). Desde el apartado Mis cuentas puedes crear subcuentas independientes (por ejemplo: Principal, Ahorros, Viaje o Efectivo).

💰 Control de Dinero Base y Saldo Automático: Define o ajusta tu importe base en cualquier momento. La aplicación suma automáticamente los beneficios/dinero recibido y descuenta cada gasto.

🏷️ Categorías personalizadas y concepto opcional: Clasifica tus gastos (Ocio, Entretenimiento, Ropa, Comida, Turismo, Otros gastos) e ingresos (Beneficio, Dinero recibido, Reembolso, Otros ingresos), con campo de motivo o concepto recomendado pero no obligatorio.

🧾 Subida y compresión inteligente de tickets: Adjunta fotografías, capturas de pantalla o documentos PDF de tus recibos. El sistema convierte y optimiza automáticamente las imágenes en el navegador para ahorrar espacio en la nube.

📄 Exportación a PDF con anexo fotográfico: Genera un documento PDF limpio con el resumen financiero, la tabla completa de movimientos y un anexo final con todas las capturas de los tickets numeradas y ajustadas sin cortes entre páginas.

📱 Instalable como App nativa (PWA): Incluye manifest.json y Service Worker (sw.js) para instalarla directamente en la pantalla de inicio en Android, iOS, Windows o macOS a pantalla completa.

🛠️ Tecnologías utilizadas

Frontend: HTML5, JavaScript moderno (ES Modules) y Tailwind CSS

Base de datos en la nube: Firebase Cloud Firestore (sincronización en tiempo real)

Generación de informes PDF: jsPDF + jsPDF-AutoTable

Procesamiento de tickets PDF: PDF.js + compresión en cliente mediante HTMLCanvasElement

Despliegue y PWA: GitHub Pages, Web App Manifest y Service Worker

📂 Estructura del repositorio

- index.html            # Aplicación principal (interfaz, lógica, compresión, PDF y conexión a Firestore)
- manifest.json         # Configuración PWA (nombre, colores, modo standalone e iconos)
- sw.js                 # Service Worker para carga rápida y soporte de instalación
- icono-192.png         # Icono de la aplicación (192x192 px)
- icono-512.png         # Icono de alta resolución (512x512 px)
- firestore.rules       # Reglas de referencia para Cloud Firestore


🚀 Instalación y despliegue propio

Si deseas clonar este proyecto y conectarlo a tu propia base de datos gratuita en Firebase:

Crear proyecto en Firebase:

Entra en Firebase Console, crea un proyecto en el plan gratuito Spark y habilita Firestore Database.

Publica las reglas incluidas en firestore.rules.

Conectar tus credenciales web:

Registra una aplicación Web (</>) en la configuración de tu proyecto de Firebase.

Sustituye el bloque const firebaseConfig = { ... } dentro de index.html por las claves de tu proyecto.

(Recomendado) En Google Cloud Console > Credenciales, restringe tu Browser key por referente HTTP para que solo acepte peticiones desde tu dominio https://tu-usuario.github.io/*.

Publicar en GitHub Pages:

Sube los archivos a tu repositorio y ve a Settings > Pages.

En Branch, selecciona main y la carpeta / (root) y guarda los cambios.

📲 Cómo instalar la App en tu dispositivo

Android / Ordenador (Chrome o Edge): Abre el enlace web y pulsa el botón verde «Instalar App» situado en la barra superior.

iPhone / iPad (Safari): Abre el enlace en Safari, toca el icono Compartir en la barra inferior y selecciona «Añadir a pantalla de inicio».

👤 Autor

Desarrollado y mantenido por itsdaniii18-del.
