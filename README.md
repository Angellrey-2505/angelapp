Proyecto: Auditoría y Seguridad de Aplicación Web con Contenedor Docker

Este repositorio documenta la configuración, pruebas de seguridad y correcciones realizadas sobre una aplicación web que corre en un contenedor Apache HTTPD, así como las metodologías y herramientas utilizadas para identificar y mitigar vulnerabilidades.

Descripción del Proyecto

Se creó una aplicación web con funcionalidades de autenticación, manejo de datos y despliegue en un contenedor Docker usando la imagen oficial de Apache HTTPD.
Posteriormente, se realizaron pruebas de seguridad estática y dinámica, además de un análisis de imagen de contenedor para detectar vulnerabilidades en dependencias y configuraciones.

Tecnologías utilizadas

Lenguajes: HTML, CSS, JavaScript

Backend / Infraestructura: Apache HTTPD en contenedor Docker

Seguridad:

SAST: Análisis estático de código para identificar vulnerabilidades

DAST: Pruebas dinámicas con OWASP ZAP

Análisis de contenedor: Trivy

Control de versiones: Git / GitHub

Pasos realizados

Creación del código y estructura de la aplicación

Implementación de HTML y CSS para la interfaz

Validaciones en JavaScript con expresiones regulares para email y contraseña

Configuración de Apache en Docker

Configuración del contenedor Docker

Creación del archivo Dockerfile:

FROM httpd:2.4
COPY index.html /usr/local/apache2/htdocs/index.html
RUN sed -i 's/^#LoadModule deflate_module/LoadModule deflate_module/' /usr/local/apache2/conf/httpd.conf \
    && sed -i 's/^#LoadModule headers_module/LoadModule headers_module/' /usr/local/apache2/conf/httpd.conf \
    && echo "<IfModule mod_headers.c>\nHeader always set X-Content-Type-Options nosniff\n</IfModule>" \
    >> /usr/local/apache2/conf/httpd.conf


Construcción de la imagen:

docker build -t angelapp:latest .


Ejecución del contenedor:

docker run -d -p 8080:80 angelapp:latest


Pruebas de seguridad SAST

Uso de herramienta de análisis estático

Detección de vulnerabilidades en:

Expresiones regulares vulnerables a ReDoS

Uso de recursos externos sin verificación de integridad (Subresource Integrity)

Uso de imagen base con usuario root

Pruebas de seguridad DAST

Uso de OWASP ZAP para análisis en ejecución

Detección de:

Falta de cabeceras de seguridad HTTP

Uso de HTTP sin HTTPS

Recursos accesibles sin autenticación

Análisis de imagen con Trivy

Ejecución:

trivy image angelapp:latest > reporte-trivy.txt


Resultados:

Vulnerabilidades de severidad alta y crítica en librerías del sistema base

Recomendación de usar versiones actualizadas de la imagen base
