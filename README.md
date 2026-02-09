# Sistema de Gestión de Horarios Universitarios

Sistema profesional para la generación automática de horarios de profesores con exportación a PDF.

## 🚀 Stack Tecnológico

- **Frontend**: JavaScript ES6+ Modules, HTML5, CSS3
- **Bundler**: Vite
- **Backend**: Node.js, Express
- **PDF**: PDFKit
- **Control de Versiones**: GitHub

## 🎨 Paleta de Colores

### Colores Principales
```css
--primary: #00f2ff;              /* Electric Cyan */
--primary-dark: #00c2cc;
--accent-purple: #b95cff;        /* Neon Purple */
--background-dark: #09090b;
--surface-dark: #121215;
--surface-highlight: #1a1a1f;
--text-main: #ffffff;
--text-muted: #9ca3af;
```

### Sombras
```css
--soft-dark: 0 10px 30px -5px rgba(0, 0, 0, 0.5);
--neon-glow: 0 0 20px rgba(0, 242, 255, 0.4);
--card-neumorphic: 5px 5px 10px #060607, -5px -5px 10px #1e1e23;
```

## 📁 Estructura del Proyecto

```
university-schedule-system/
├── client/                 # SPA Frontend
│   ├── src/
│   │   ├── components/    # Componentes UI
│   │   ├── services/      # Servicios API
│   │   ├── utils/         # Utilidades
│   │   ├── styles/        # Estilos CSS
│   │   └── assets/        # Recursos estáticos
│   ├── public/            # Archivos públicos
│   └── package.json
│
├── server/                # API Backend
│   ├── src/
│   │   ├── routes/       # Rutas Express
│   │   ├── controllers/  # Controladores
│   │   ├── services/     # Lógica de negocio
│   │   ├── utils/        # Utilidades
│   │   └── middleware/   # Middlewares
│   ├── data/             # JSON de profesores
│   └── package.json
│
├── docs/                 # Documentación
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

## 🔧 Instalación

### Requisitos Previos
- Node.js >= 18.0.0
- npm >= 9.0.0

### Pasos

```bash
# Clonar repositorio
git clone <repository-url>
cd university-schedule-system

# Instalar dependencias
npm install
```

## 🏃‍♂️ Uso

### Desarrollo

```bash
# Iniciar cliente y servidor simultáneamente
npm run dev

# O individualmente:
npm run dev:client  # Frontend en http://localhost:5173
npm run dev:server  # Backend en http://localhost:3000
```

### Producción

```bash
# Compilar cliente
npm run build

# Iniciar servidor
npm start
```

## 📋 Funcionalidades

1. **Gestión de Profesores**
   - Carga desde API JSON
   - Visualización de perfiles
   - Evaluación automática

2. **Generación de Horarios**
   - Asignación basada en perfil
   - Tipo de licenciatura
   - Enfoque del profesor

3. **Exportación PDF**
   - Horario estructurado
   - Información de perfil
   - Clases asignadas

## 🤝 Contribución

1. Fork el proyecto
2. Crea tu rama (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

MIT License - ver archivo [LICENSE](LICENSE) para más detalles.

## 📚 Documentación

- [Documentación Técnica](docs/TECHNICAL.md)
- [Guía de API](docs/API.md)
- [Guía de Diseño](docs/DESIGN.md)

## 🔗 Configuración Windows

El proyecto está configurado para desarrollo en Windows:
- Line endings: CRLF
- Paths compatibles con Windows
- Scripts npm compatibles con cmd/PowerShell