# Curso de Keycloak 🛡️

Este repositorio acompaña la serie de videos del curso de Keycloak. Aquí encontrarás la configuración inicial, ejemplos en Docker, y las instrucciones para desplegar un servidor Keycloak paso a paso.

---

## Contenido

- Enlaces útiles y documentación oficial para que puedas profundizar.

- `docker-compose.yml` — archivo para desplegar Keycloak + PostgreSQL con Docker Compose.  



---

## Enlaces útiles

- [Documentación oficial de Keycloak](https://www.keycloak.org/documentation)  
- [Sitio principal de Keycloak](https://www.keycloak.org/)  
- [Acerca de Red Hat](https://www.redhat.com/en/about)  
- [Guía “Getting Started” con Docker](https://www.keycloak.org/getting-started/getting-started-docker)

---

## Despliegue con Docker

Para desplegar Keycloak + PostgreSQL localmente:

1. Clona este repositorio.  
2. Asegúrate de tener Docker y Docker Compose instalados.  
3. Desde la carpeta del repositorio, ejecuta:

   ```bash
   docker compose up -d
