# 🚀 Proyecto QA Automatización - Sistema de Pruebas E2E con Playwright

[![Playwright](https://img.shields.io/badge/Playwright-v1.58.2-45ba4b?style=for-the-badge&logo=playwright)](https://playwright.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)

> Sistema profesional de automatización de pruebas End-to-End con generación automática de reportes en múltiples formatos, ejecución programada y CI/CD.

---

## 📋 Descripción

Sistema completo de automatización QA que ejecuta pruebas E2E en múltiples navegadores (Chromium, Firefox, WebKit), genera reportes profesionales en HTML, Excel, CSV y JSON, y se ejecuta automáticamente cada hora mediante Windows Task Scheduler.

### ✨ Características Principales

- ✅ **Pruebas Multi-Navegador**: Ejecución simultánea en Chromium, Firefox y WebKit
- 📊 **Reportes Automáticos**: Generación en HTML, Excel, CSV y JSON
- ⏰ **Ejecución Programada**: Automatización cada hora con Task Scheduler
- 📧 **Notificaciones Email**: Alertas automáticas cuando fallan pruebas
- ☁️ **Integración Google Drive**: Subida automática de reportes
- 🔄 **CI/CD**: Integración con GitHub Actions
- 📝 **Logs Históricos**: Registro completo de ejecuciones

---

## 🎯 Resultados Actuales

```
✅ 9/9 pruebas pasadas
🎯 100% de tasa de éxito
🌐 Cobertura en 3 navegadores
⏱️ Tiempo de ejecución: 19.3s
```

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Playwright** | v1.58.2 | Framework de testing E2E |
| **TypeScript** | Latest | Lenguaje de programación |
| **Node.js** | Latest | Runtime de JavaScript |
| **ExcelJS (xlsx)** | v0.18.5 | Generación de reportes Excel |
| **json2csv** | v6.0.0 | Conversión a formato CSV |
| **Nodemailer** | v8.0.1 | Envío de emails |
| **Google APIs** | v171.4.0 | Integración con Drive |

---

## 📁 Estructura del Proyecto

```
reportes-cada-una-hora/
├── 📂 tests/
│   ├── pruebas.spec.ts              # Suite de pruebas principales
│   └── example.spec.ts              # Ejemplos de Playwright
├── 📂 .github/
│   └── workflows/
│       └── playwright.yml           # CI/CD con GitHub Actions
├── 📄 generar-matriz.js             # Generador de reportes HTML matriz
├── 📄 generarReporte.js             # Generador de reportes en consola
├── 📄 generarReportePRO.js          # Sistema completo de reportes
├── 📄 enviarMail.js                 # Sistema de notificaciones email
├── 📄 subirDrive.js                 # Integración con Google Drive
├── 📄 ejecutar-pruebas.bat          # Script de ejecución Windows
├── 📄 ejecutar-sistema-pro.bat      # Sistema completo automatizado
├── 📄 crear-tarea-programada.ps1    # Configuración Task Scheduler
├── 📄 playwright.config.ts          # Configuración de Playwright
├── 📄 package.json                  # Dependencias del proyecto
├── 📄 .gitignore                    # Archivos ignorados por Git
├── 📄 README.md                     # Documentación técnica
├── 📄 README-PRO.md                 # Documentación avanzada
├── 📄 INSTRUCCIONES-AUTOMATIZACION.md # Guía de configuración
├── 📄 GUIA-LINKEDIN.md              # Guía para publicación
├── 🌐 presentacion-linkedin.html    # Presentación visual
└── 🌐 resultados-linkedin.html      # Visualización de resultados
```

---

## 🧪 Pruebas Implementadas

### 1. **Login Válido** 🔐
- Abre el modal de login
- Completa credenciales de usuario
- Verifica que el usuario aparezca en el navbar
- **Navegadores**: Chromium, Firefox, WebKit
- **Estado**: ✅ Pasando

### 2. **Navegación por Categorías** 📱
- Navega a la categoría "Laptops"
- Verifica que se muestren productos
- Valida elementos de la interfaz
- **Navegadores**: Chromium, Firefox, WebKit
- **Estado**: ✅ Pasando

### 3. **Visualización de Producto** 🛒
- Hace clic en un producto
- Verifica que se muestre el detalle
- Valida botón "Add to cart"
- **Navegadores**: Chromium, Firefox, WebKit
- **Estado**: ✅ Pasando

**Sitio de pruebas**: [Demoblaze.com](https://www.demoblaze.com) - E-commerce de demostración

---

## 🚀 Instalación y Configuración

### Requisitos Previos

- Node.js (v16 o superior)
- Git
- Windows 10/11 (para Task Scheduler)

### Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/daifer-18/Proyecto-QA-Automatizacion.git
cd Proyecto-QA-Automatizacion
```

### Paso 2: Instalar Dependencias

```bash
npm install
```

### Paso 3: Instalar Navegadores de Playwright

```bash
npx playwright install
```

---

## 📊 Uso del Sistema

### Ejecución Manual de Pruebas

```bash
# Ejecutar todas las pruebas
npm test

# Ejecutar en un navegador específico
npm run test:chromium
npm run test:firefox
npm run test:webkit

# Ejecutar con interfaz visual
npm run test:ui

# Ejecutar en modo debug
npm run test:debug
```

### Generación de Reportes

```bash
# Generar reporte HTML tipo matriz
node generar-matriz.js

# Generar reporte en consola
node generarReporte.js

# Sistema completo de reportes (HTML + Excel + CSV + JSON)
npm run generar-reportes

# Ejecutar todo (pruebas + reportes)
npm run sistema-completo
```

### Ver Reportes

```bash
# Abrir reporte HTML de Playwright
npm run report

# Ver reporte en consola
cat reporte-consola.txt

# Abrir reporte matriz
Start-Process reporte-matriz.html
```

---

## ⏰ Automatización (Ejecución Cada Hora)

### Opción 1: Script Automático (Recomendado)

```powershell
# Ejecutar como Administrador
.\crear-tarea-programada.ps1
```

### Opción 2: Configuración Manual

Consulta el archivo `INSTRUCCIONES-AUTOMATIZACION.md` para instrucciones detalladas.

### Gestión de la Tarea Programada

```powershell
# Ver estado
Get-ScheduledTask -TaskName "Reportes-Playwright-Cada-Hora"

# Ejecutar manualmente
Start-ScheduledTask -TaskName "Reportes-Playwright-Cada-Hora"

# Deshabilitar
Disable-ScheduledTask -TaskName "Reportes-Playwright-Cada-Hora"

# Eliminar
Unregister-ScheduledTask -TaskName "Reportes-Playwright-Cada-Hora" -Confirm:$false
```

---

## 📧 Configuración de Notificaciones Email

1. Edita `enviarMail.js` con tus credenciales
2. Configura las variables de entorno o credenciales
3. Ejecuta: `npm run enviar-email`

---

## ☁️ Integración con Google Drive

1. Configura las credenciales de Google API
2. Edita `subirDrive.js` con tu configuración
3. Ejecuta: `npm run subir-drive`

---

## 🔄 CI/CD con GitHub Actions

El proyecto incluye configuración de GitHub Actions en `.github/workflows/playwright.yml` que:

- ✅ Ejecuta pruebas en cada push
- ✅ Genera reportes automáticamente
- ✅ Sube artefactos de pruebas
- ✅ Notifica resultados

---

## 📈 Ejemplo de Reporte Matriz

```
========================================
       REPORTE POR NAVEGADOR
========================================

┌─────────────────────────────────────┬───────────┬───────────┬───────────┐
│ Prueba                              │ chromium  │ firefox   │ webkit    │
├─────────────────────────────────────┼───────────┼───────────┼───────────┤
│ Login válido                        │ ✅ PASÓ   │ ✅ PASÓ   │ ✅ PASÓ   │
│ Navegación por categorías           │ ✅ PASÓ   │ ✅ PASÓ   │ ✅ PASÓ   │
│ Visualización de producto           │ ✅ PASÓ   │ ✅ PASÓ   │ ✅ PASÓ   │
└─────────────────────────────────────┴───────────┴───────────┴───────────┘

Total: 9/9 pruebas pasadas ✅
```

---

## 🎯 Roadmap / Próximas Mejoras

- [ ] Agregar más casos de prueba (carrito, checkout, registro)
- [ ] Dashboard web con histórico de resultados
- [ ] Integración con Slack para notificaciones
- [ ] Reportes con gráficos y tendencias
- [ ] Pruebas de rendimiento (performance testing)
- [ ] Integración con bases de datos
- [ ] Soporte para múltiples entornos (dev, staging, prod)

---

## 👤 Autor

**Daifer**
- 📧 Email: daianaanabelfer1@gmail.com
- 💼 LinkedIn: [Tu perfil de LinkedIn]
- 🐙 GitHub: [@daifer-18](https://github.com/daifer-18)

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para más detalles.

---

## 🆘 Soporte y Troubleshooting

### Problemas Comunes

**Error: "Playwright no está instalado"**
```bash
npx playwright install
```

**Error: "Node.js no encontrado"**
- Instala Node.js desde [nodejs.org](https://nodejs.org/)

**Error: "Git no reconocido"**
- Instala Git desde [git-scm.com](https://git-scm.com/)

**Las pruebas fallan**
- Verifica la conexión a internet
- Revisa los logs: `cat logs-ejecucion.txt`
- Ejecuta en modo debug: `npm run test:debug`

---

## 🙏 Agradecimientos

- [Playwright](https://playwright.dev/) - Framework de testing
- [Demoblaze](https://www.demoblaze.com) - Sitio de pruebas
- Comunidad de QA y Testing

---

## 📞 Contacto

¿Tienes preguntas o sugerencias? 

- 📧 Email: daianaanabelfer1@gmail.com
- 🐛 Issues: [GitHub Issues](https://github.com/daifer-18/Proyecto-QA-Automatizacion/issues)
- 💬 Discusiones: [GitHub Discussions](https://github.com/daifer-18/Proyecto-QA-Automatizacion/discussions)

---

<div align="center">

**⭐ Si te gustó este proyecto, dale una estrella en GitHub ⭐**

Hecho con ❤️ por Daifer

</div>
