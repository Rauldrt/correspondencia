# Correspondencia - Cartas Formales, CRM y Envíos Masivos ✉️

Sistema web profesional para la redacción, personalización y seguimiento comercial de correspondencia formal y notas de auspicio, con asistencia de IA (Google Gemini 4), membretes dinámicos, gestión de logos de auspiciantes y exportación multiformato.

Diseñado originalmente para la conmemoración del 20° Aniversario de **Supermercado Noelia** (Wanda, Misiones).

---

## 🚀 Características Principales

### 📄 Generador y Editor de Cartas
- **Visualización A4 interactiva** en tiempo real.
- **Variables dinámicas inteligentes**: `{{empresa}}`, `{{contacto}}`, `{{aporte}}`, `{{fecha_limite}}`, `{{lugar}}`, etc.
- **Biblioteca de Plantillas**: 4 modelos predefinidos y soporte para crear, guardar y eliminar plantillas personalizadas.
- **Membretes y Firmas**: Personalización de logo comercial, estilos de encabezado (aniversario, corporativo, minimalista), temas de color y firma digital en Canvas.

### 🤖 Asistente de Redacción con IA (Google Gemini 4)
- Integrado con la última generación de modelos de Google: `gemini-4-hydrogen`, `gemini-4-neon`, `gemini-4-carbon`, `gemini-4-argon`, etc.
- Detección automática en vivo de modelos disponibles desde Google AI Studio vía API.
- Acciones predefinidas: *Redactar desde cero*, *Hacer muy formal*, *Persuasiva*, *Directa al grano*, *Corregir sintaxis*.
- **Seguridad**: Clave de API almacenada exclusivamente en el navegador local (`localStorage`), excluida por defecto en las exportaciones para evitar fugas.

### 👥 CRM de Proveedores y Seguimiento
- Estados de seguimiento: *Pendiente*, *Enviada*, *Confirmado (Aceptó)*, *En seguimiento*, *Declinó*.
- Registro de aporte/auspicio prometido y notas de contacto.
- **Logos de colaboradores**: Carga, compresión automática y almacenamiento de logos en alta resolución para proyección en eventos.
- **Descarga masiva de logos en ZIP**: Empaqueta todos los logos de auspiciantes en un `.zip` listo para proyectar en pantallas gigantes.
- **Importación y Exportación**: Soporte para copiar y pegar desde Excel/CSV y exportar reportes de seguimiento.

### 📤 Envíos y Exportaciones
- Menú desplegable unificado:
  - **WhatsApp**: Envío directo con texto preformateado.
  - **WhatsApp + PDF**: Generación de PDF y mensaje de apertura de chat.
  - **Email**: Apertura en cliente de correo con destinatario y cuerpo.
  - **Descargas**: PDF (jsPDF formal A4), Microsoft Word (.doc), Copiar texto, Impresión directa.
  - **Descarga masiva en ZIP**: Descarga de todas las cartas en formato PDF en un solo clic.

---

## 🛠️ Tecnologías

- **HTML5 / CSS3 / JavaScript (Vanilla / ES6+)**
- **Tailwind CSS** (CDN)
- **Lucide Icons**
- **jsPDF** (Generación de PDF vectorial en el cliente)
- **JSZip** (Empaquetado masivo en ZIP)
- **Google Gemini API** (Google AI Studio)

---

## 🌐 Despliegue en Vercel

Este proyecto es una SPA (Single Page Application) estática sin dependencias de compilación en servidor. Puede desplegarse directamente en Vercel conectando este repositorio.
