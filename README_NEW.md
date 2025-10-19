# 🚀 MCP Atlassian Server

> **Integración inteligente de Jira y Confluence con GitHub Copilot a través del Model Context Protocol (MCP)**

[![GitHub](https://img.shields.io/badge/GitHub-felucchesi85-blue?logo=github)](https://github.com/felucchesi85/mcp-atlassian)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Required-2496ED?logo=docker)](https://www.docker.com/)

## 📖 ¿Qué es este proyecto?

Este proyecto implementa un **servidor MCP (Model Context Protocol)** que permite a **GitHub Copilot** interactuar directamente con **Jira** y **Confluence** usando lenguaje natural. 

### 🎯 Problema que resuelve

Tradicionalmente, para interactuar con Jira o Confluence necesitas:
- ✋ Abrir el navegador
- 🔍 Buscar manualmente tickets o documentación
- 🔄 Cambiar de contexto entre VS Code y el navegador
- 📝 Recordar sintaxis de JQL (Jira Query Language)

### ✨ La solución

Con este proyecto puedes hacer todo esto **sin salir de VS Code**, usando **lenguaje natural** en GitHub Copilot Chat:

```
💬 "¿Tengo tickets asignados?"
💬 "Busca documentación sobre API en Confluence"
💬 "Crea un bug urgente en el proyecto JPA"
💬 "Muéstrame los tickets de alta prioridad"
```

## 🏗️ Arquitectura

```
┌─────────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│   GitHub Copilot    │ ←──→ │   MCP Server     │ ←──→ │  Atlassian Cloud    │
│   (VS Code Chat)    │      │ (localhost:9000) │      │ (Jira + Confluence) │
└─────────────────────┘      └──────────────────┘      └─────────────────────┘
```

**Componentes:**
- **GitHub Copilot Chat**: Interfaz de usuario en VS Code
- **MCP Server**: Servidor intermediario que traduce lenguaje natural a llamadas API
- **Atlassian APIs**: APIs REST de Jira y Confluence

## 🎥 Demostración

### Antes (Método tradicional):
1. Abrir navegador
2. Ir a Jira
3. Buscar tickets manualmente
4. Copiar información
5. Volver a VS Code

### Ahora (Con MCP):
1. En VS Code Chat: `"¿Tengo tickets asignados?"`
2. ✅ ¡Listo! Respuesta instantánea

## 🛠️ Tecnologías Utilizadas

- **Model Context Protocol (MCP)**: Protocolo para conectar LLMs con herramientas externas
- **Docker**: Contenedorización del servidor MCP
- **GitHub Copilot**: Asistente de IA en VS Code
- **Jira REST API**: Integración con Jira
- **Confluence REST API**: Integración con Confluence
- **Server-Sent Events (SSE)**: Protocolo de comunicación en tiempo real

## ⚡ Inicio Rápido

### Prerequisitos

- ✅ Docker Desktop instalado y corriendo
- ✅ VS Code con extensiones:
  - GitHub Copilot
  - GitHub Copilot Chat
- ✅ Cuenta de Atlassian Cloud (Jira/Confluence)
- ✅ Git Bash (para Windows)

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/felucchesi85/mcp-atlassian.git
cd mcp-atlassian
```

### 2️⃣ Configurar credenciales

1. **Obtener API Token de Atlassian:**
   - Ve a: https://id.atlassian.com/manage-profile/security/api-tokens
   - Crea un nuevo token
   - Cópialo (¡solo se muestra una vez!)

2. **Crear archivo `.env`:**

```bash
cp .env.example .env
```

3. **Editar `.env` con tus credenciales:**

```bash
# Confluence Configuration
CONFLUENCE_URL=https://tu-dominio.atlassian.net/wiki
CONFLUENCE_USERNAME=tu-email@ejemplo.com
CONFLUENCE_API_TOKEN=tu-api-token-aqui

# Jira Configuration
JIRA_URL=https://tu-dominio.atlassian.net
JIRA_USERNAME=tu-email@ejemplo.com
JIRA_API_TOKEN=tu-api-token-aqui
```

### 3️⃣ Iniciar el servidor

**Opción A - Usando Docker directamente:**
```bash
docker run --rm -d --name mcp-atlassian -p 9000:9000 --env-file .env ghcr.io/sooperset/mcp-atlassian:latest --transport sse --port 9000 -v
```

**Opción B - Usando el script de gestión:**
```bash
./mcp-manager.sh start
```

**Opción C - Usando VS Code Tasks:**
1. `Ctrl+Shift+P`
2. "Tasks: Run Task"
3. Seleccionar "▶️ Start MCP Atlassian (Interactive)"

### 4️⃣ Verificar que esté funcionando

```bash
# Ver estado
docker ps

# Ver logs
docker logs -f mcp-atlassian

# Verificar endpoint de salud
curl http://localhost:9000/healthz
```

Deberías ver: `{"status":"ok"}`

### 5️⃣ Usar con GitHub Copilot

1. Abre **GitHub Copilot Chat** en VS Code
2. Escribe en lenguaje natural:

```
@workspace ¿Tengo tickets asignados en Jira?

@workspace Busca documentación sobre "API" en Confluence

@workspace Crea un ticket de bug en el proyecto JPA

@workspace Muéstrame los tickets de alta prioridad
```

## 💡 Casos de Uso

### 📊 Jira

| Acción | Comando en Lenguaje Natural |
|--------|----------------------------|
| Ver tickets asignados | `"¿Tengo tickets asignados?"` |
| Buscar bugs | `"Muéstrame los bugs de alta prioridad"` |
| Crear ticket | `"Crea un bug urgente sobre el login"` |
| Actualizar estado | `"Cambia el ticket JPA-20 a En Progreso"` |
| Ver proyectos | `"¿Qué proyectos de Jira tengo?"` |

### 📚 Confluence

| Acción | Comando en Lenguaje Natural |
|--------|----------------------------|
| Buscar documentación | `"Busca docs sobre API en Confluence"` |
| Ver páginas | `"¿Qué documentos hay en Confluence?"` |
| Crear página | `"Crea una página con el resumen del proyecto"` |
| Ver página específica | `"Muéstrame la página 'Prueba MCP'"` |

## 🎯 ¿Qué puedes hacer?

### ✅ Operaciones de Jira

- 🔍 **Buscar tickets** por proyecto, estado, prioridad, asignado
- ➕ **Crear tickets** (bugs, tareas, stories)
- ✏️ **Actualizar tickets** (estado, asignado, prioridad)
- 💬 **Agregar comentarios** a tickets
- 🔗 **Ver enlaces** entre tickets
- 📊 **Obtener proyectos** disponibles
- ⏱️ **Registrar tiempo** de trabajo (worklogs)

### ✅ Operaciones de Confluence

- 🔍 **Buscar páginas** por contenido o título
- 📄 **Ver páginas** completas con contenido
- ➕ **Crear páginas** nuevas
- ✏️ **Actualizar páginas** existentes
- 🏷️ **Gestionar etiquetas** (labels)
- 💬 **Agregar comentarios** a páginas

## 📁 Estructura del Proyecto

```
mcp-atlassian/
├── .devcontainer/          # Configuración de Dev Container
│   └── devcontainer.json   # Configuración automática
├── .vscode/                # Configuración de VS Code
│   ├── mcp.json           # Configuración del servidor MCP
│   ├── tasks.json         # Tareas automatizadas
│   └── settings.json      # Configuración del workspace
├── .env.example           # Template de credenciales
├── .env                   # Credenciales reales (NO SUBIR A GIT)
├── .gitignore            # Archivos ignorados por Git
├── mcp-manager.sh        # Script de gestión del servidor
├── setup.sh              # Script de configuración inicial
├── bootstrap.sh          # Script de bootstrap automático
└── README.md             # Este archivo
```

## 🔧 Gestión del Servidor

### Comandos disponibles

```bash
# Iniciar servidor
./mcp-manager.sh start

# Detener servidor
./mcp-manager.sh stop

# Ver estado
./mcp-manager.sh status

# Ver logs en tiempo real
./mcp-manager.sh logs

# Modo interactivo (ver logs en consola)
./mcp-manager.sh interactive

# Eliminar contenedor
./mcp-manager.sh delete
```

### Usando Docker directamente

```bash
# Iniciar
docker run --rm -d --name mcp-atlassian -p 9000:9000 --env-file .env ghcr.io/sooperset/mcp-atlassian:latest --transport sse --port 9000 -v

# Detener
docker stop mcp-atlassian

# Ver logs
docker logs -f mcp-atlassian

# Ver estado
docker ps --filter name=mcp-atlassian
```

## 🔐 Seguridad

### ⚠️ IMPORTANTE

- ✅ El archivo `.env` está en `.gitignore` - **NUNCA se sube a Git**
- ✅ Usa `.env.example` como template sin credenciales reales
- ✅ Tu API token tiene los mismos permisos que tu usuario
- ✅ Revoca tokens que no uses en: https://id.atlassian.com/manage-profile/security/api-tokens

### Buenas prácticas

1. **Rotar tokens periódicamente**
2. **Usar tokens con permisos mínimos necesarios**
3. **No compartir tokens en chat, correo, etc.**
4. **Revocar tokens inmediatamente si se comprometen**

## 🐛 Solución de Problemas

### El servidor no inicia

**Problema:** `Docker: error during connect`

**Solución:** Asegúrate de que Docker Desktop esté corriendo

```bash
# Verificar Docker
docker --version
docker ps
```

### No aparecen las herramientas MCP en VS Code

**Solución:**

1. Verifica que el servidor esté corriendo:
```bash
curl http://localhost:9000/healthz
```

2. Verifica que `.vscode/mcp.json` exista y apunte a `http://127.0.0.1:9000/sse`

3. Reinicia VS Code

### Error 403 o 401 de Atlassian

**Problema:** Credenciales incorrectas o token expirado

**Solución:**

1. Verifica que tu API token sea correcto
2. Verifica que tu email sea el correcto
3. Crea un nuevo token si es necesario

### El servidor se detiene solo

**Problema:** El contenedor Docker se cierra inesperadamente

**Solución:** Ver los logs para identificar el error:
```bash
docker logs mcp-atlassian
```

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📚 Referencias y Recursos

### Documentación Oficial

- [Model Context Protocol](https://modelcontextprotocol.io/) - Documentación del protocolo MCP
- [VS Code MCP Documentation](https://code.visualstudio.com/docs/copilot/chat/mcp-servers) - Guía de VS Code
- [GitHub Copilot](https://github.com/features/copilot) - Documentación de Copilot
- [Jira REST API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/) - API de Jira
- [Confluence REST API](https://developer.atlassian.com/cloud/confluence/rest/v2/) - API de Confluence

### Proyectos Relacionados

- [MCP Atlassian Original](https://github.com/sooperset/mcp-atlassian) - Implementación original del servidor
- [FastMCP](https://github.com/modelcontextprotocol/fastmcp) - Framework para crear servidores MCP

## 📝 Notas Técnicas

### ¿Por qué usar MCP?

**MCP (Model Context Protocol)** es un protocolo abierto que permite:
- 🔌 Conectar LLMs (como GitHub Copilot) con herramientas externas
- 🚀 Extender las capacidades de los asistentes de IA
- 🔄 Comunicación bidireccional en tiempo real
- 📦 Arquitectura plug-and-play

### ¿Cómo funciona internamente?

1. **Usuario** pregunta en lenguaje natural en GitHub Copilot Chat
2. **GitHub Copilot** interpreta la pregunta y decide qué herramienta MCP usar
3. **VS Code** se conecta al servidor MCP via SSE (`http://localhost:9000/sse`)
4. **Servidor MCP** traduce la solicitud a llamadas API de Jira/Confluence
5. **Atlassian APIs** procesan la solicitud y devuelven datos
6. **Servidor MCP** formatea la respuesta
7. **GitHub Copilot** presenta la respuesta al usuario de forma amigable

## 🎓 Aprendizajes y Casos de Uso

Este proyecto fue creado para:
- ✅ Aprender sobre Model Context Protocol
- ✅ Experimentar con integraciones de GitHub Copilot
- ✅ Automatizar flujos de trabajo con Jira/Confluence
- ✅ Demostrar capacidades de IA en desarrollo

## 👨‍💻 Autor

**Fernando Lucchesi**
- GitHub: [@felucchesi85](https://github.com/felucchesi85)
- Email: fernando.lucchesi.gabriel@gmail.com

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

---

⭐ **Si este proyecto te resultó útil, dale una estrella en GitHub!**

🐛 **¿Encontraste un bug?** Abre un [issue](https://github.com/felucchesi85/mcp-atlassian/issues)

💡 **¿Tienes una sugerencia?** Abre un [discussion](https://github.com/felucchesi85/mcp-atlassian/discussions)
