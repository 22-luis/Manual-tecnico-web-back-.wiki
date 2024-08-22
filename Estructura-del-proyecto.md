```
└── 📁pensum-backend
    └── 📁.git
        └── 📁hooks/
        └── 📁info/
        └── 📁logs/
        └── 📁objects/
        └── 📁refs/
        └── config
        └── description
        └── FETCH_HEAD
        └── HEAD
        └── index
        └── ORIG_HEAD
        └── packed-refs
    └── 📁.github/
    └── 📁.husky/
    └── 📁k8s/
    └── 📁scripts
        └── deploy.sh
    └── 📁src
        └── 📁common
            └── 📁decorators/
            └── 📁enums/
            └── 📁filters/
            └── 📁guards/
            └── 📁helpers/
            └── 📁schemas/
            └── 📁types/
        └── 📁config/
        └── 📁modules
            └── 📁academic/
            └── 📁auth/
            └── 📁cloudinary/
            └── 📁curriculum/
            └── 📁faculty/
            └── 📁health/
            └── 📁socket/
            └── 📁subject/
            └── 📁user/
        └── 📁templates
            └── reset-password.hbs
            └── reset-password.hbs.json
            └── welcome.hbs
            └── welcome.hbs.json
        └── app.module.ts
        └── main.ts
    └── 📁test/
    └── .dockerignore
    └── .env.example
    └── .eslintignore
    └── .eslintrc.js
    └── .gitignore
    └── .npmrc
    └── .prettierignore
    └── .prettierrc
    └── commitlint.config.ts
    └── docker-compose.yml
    └── Dockerfile
    └── Jenkinsfile
    └── nest-cli.json
    └── package.json
    └── pnpm-lock.yaml
    └── README.md
    └── tsconfig.build.json
    └── tsconfig.json
```
# Descripción de carpetas y archivos en pensum-backkend

* 📁.github: Define el flujo de trabajo para construir, probar y publicar una imagen Docker automáticamente.
* 📁.husky: Gestionar y configurar hooks de Git.
* 📁k8s: Archivos de configuración para desplegar y gestionar la aplicación en un clúster de Kubernetes
* 📁scripts: Scripts útiles para automatizar tareas del proyecto, como la construcción, despliegue o mantenimiento.
* 📁src: Código fuente de la aplicación.
* 📁test: carpeta de pruebas para la aplicación.
* .dockerignore: Lista de archivos y directorios que Docker debe ignorar.
* .env.example: Archivo de ejemplo de variables de entorno para configuración local.
* .eslintignore: Lista de archivos y directorios que eslint debe ignorar.
* .eslintrc.js: Configuración de ESLint para el análisis estático del código.
* .gitignore: Lista de archivos y directorios que Git debe ignorar.
* .npmrc: Configuración de NPM, como proxies y registries personalizados.
* .prettierignore: Lista de archivos y directorios que Prettier debe ignorar.
* .prettierrc: Configuración de Prettier para formatear el código.
* commitlint.config.ts: Configuración para validar mensajes de commit según ciertas convenciones.
* docker-compose.yml: Definición de servicios, redes y volúmenes para Docker Compose.
* Dockerfile: Instrucciones para construir la imagen Docker de la aplicación.
* Jenkinsfile: Configuración del pipeline de integración y entrega continua en Jenkins.
* nest-cli.json: Configuración del CLI de NetsJS para la gestión del proyecto.
* package.json: Información del proyecto y listado de dependencias para NPM
* pnpm-lock.yaml: Archivo de bloqueo de dependencias para PNPM, asegurando versiones consistentes.
* tsconfig.build.json: Configuración específica para la compilación de TypeScript en producción.
* tsconfig.json: Configuración del compilador TypeScript.

# Descripción de carpetas y archivos en carpeta common

# Descripción de carpetas y archivos en carpeta config

# Descripción de carpetas y archivos en carpeta modules