# 🐳 Docker Demo

Una aplicación simple de servidor HTTP en Python, containerizada con Docker.

## 📋 Descripción

Este proyecto es una demostración básica de cómo containerizar una aplicación Python con Docker. La aplicación consiste en un servidor HTTP simple que responde "Hello, World!" en el puerto 8000.

## 🛠️ Tecnologías

- **Python 3.11** - Lenguaje de programación
- **Docker** - Containerización

## 📁 Estructura del Proyecto

```
docker-demo/
├── app.py          # Servidor HTTP simple
├── Dockerfile      # Configuración del contenedor
└── README.md       # Este archivo
```

## 🚀 Uso

### Requisitos Previos

- [Docker](https://www.docker.com/get-started) instalado en tu sistema

### Construir la Imagen

```bash
docker build -t docker-demo .
```

### Ejecutar el Contenedor

```bash
docker run -p 8000:8000 docker-demo
```

### Probar la Aplicación

Abre tu navegador y visita:

```
http://localhost:8000
```

O usa curl desde la terminal:

```bash
curl http://localhost:8000
```

Deberías ver el mensaje: **Hello, World!**

## 🐳 Comandos Docker Útiles

| Comando | Descripción |
|---------|-------------|
| `docker build -t docker-demo .` | Construir la imagen |
| `docker run -p 8000:8000 docker-demo` | Ejecutar el contenedor |
| `docker run -d -p 8000:8000 docker-demo` | Ejecutar en segundo plano |
| `docker ps` | Ver contenedores activos |
| `docker stop <container_id>` | Detener un contenedor |
| `docker images` | Ver imágenes disponibles |

## 📝 Licencia

Este proyecto es de uso libre para fines educativos y de demostración.
