# Laora Tech

Sitio web de Laora Tech: agendas, páginas web, sistemas y soporte técnico. Es una página estática: no necesita instalación ni base de datos.

- `index.html`: toda la página. El número de WhatsApp se cambia en la línea `const WHATSAPP = "";`, con 57 al inicio y sin espacios. Mientras esté vacía, los botones abren el correo.
- `assets/`: logos, imágenes y fuentes (licencia OFL).

Para publicarla en Cloudflare Pages: conectar este repositorio, sin comando de compilación y con `/` como carpeta de salida.
