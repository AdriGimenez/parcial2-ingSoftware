# Parcial Git y Docker - Página Web Personal

## Descripción
Aplicación web estática realizada para recuperatorio de Ingenieria de Software.

El proyecto consiste en una página HTML servida mediante un contenedor Docker con Nginx.

Durante el desarrollo se utilizó una rama llamada ```desarrollo```, donde se agregaron mejoras al proyecto y luego se integraron a la rama ```main``` mediante merge.

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript
- Docker
- Nginx Alpine
- Git
- GitHub
- Docker Hub

## Requisitos previos
Para ejecutar este proyecto se necesita tener instalado:
- Git
- Docker Desktop

---

## Repositorio en GitHub
```text
https://github.com/AdriGimenez/parcial2-ingSoftware
```

---

## Imagen publicada en Docker Hub
```text
https://hub.docker.com/r/adrigimenez92/parcial02-ingsoftware
```

---

## Instalación
Clonar el repositorio: 
```powershell
git clone https://github.com/AdriGimenez/parcial02-ingSoftware.git
cd parcial02-ingSoftware
```

---

## Construcción de la imagen Docker
Desde la carpeta raíz del proyecto, ejecutar:
```powershell
docker build -t adrigimenez92/parcial02-ingsoftware:1.0 .
```
Este comando construye la imagen Docker del proyecto utilizando el archivo ```Dockerfile```

---

## Ejecución del contenedor
```powershell
docker run -d -p 8080:80 --name parcial02-container adrigimenez92/parcial02-ingsoftware:1.0
```

---

## Acceso a la aplicación
Abrir en el navegador:
```text
http://localhost:8080
```

---

## Detener contenedor
```powershell
docker stop parcial02-container
```
---
 
## Desarrollado por
Adriana Noemí Gimenez.