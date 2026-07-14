# DevOps Automation & Alerting Workflow 🚀

Este repositorio contiene el desarrollo de la **Práctica 4** de la materia **Electiva II: DevOps**. En este laboratorio se profundiza en las capacidades de **automatización orientada a eventos** dentro del ciclo de vida del software, utilizando un script base en **Node.js** y configurando un sistema de flujos automatizados (Workflows) en la nube a través de **GitHub Actions**.

El objetivo es demostrar cómo reaccionar de manera automática ante eventos específicos del repositorio para ejecutar tareas informativas o de control.

---

## 🛠️ Conceptos de DevOps Implementados

*   **Automatización de Eventos (Event-Driven Automation):** Configuración de flujos que responden de forma automática a disparadores (*triggers*) dentro de la plataforma de control de versiones.
*   **Gestión de Alertas y Notificaciones:** Automatización de flujos informativos (`alerta.yml`) que simplifican el monitoreo del estado del repositorio o del equipo de desarrollo.
*   **Entornos de Ejecución Básicos (Backend Sourcing):** Orquestación y ejecución de scripts sencillos de Node.js como paso inicial para tareas de integración más robustas.

---

## 📁 Estructura del Repositorio

*   **`index.js`**: Archivo de entrada de Node.js que ejecuta un script básico para validar el correcto funcionamiento de la ejecución en la consola (`console.log(" Hola, Mundo!")`).
*   **.github/workflows/alerta.yml**: Archivo de configuración declarativo estructurado en YAML encargado de definir las reglas, eventos disparadores y los pasos necesarios para procesar las alertas del repositorio de manera automática.

---

## 🧰 Tecnologías y Herramientas Utilizadas

*   **Entorno de Ejecución:** Node.js.
*   **Orquestador de Automatización:** GitHub Actions.
*   **Lenguajes:** JavaScript / YAML.

---

## 🚀 Cómo Funciona el Workflow

El flujo diseñado en `alerta.yml` está optimizado para actuar bajo condiciones automatizadas:

1. **Trigger:** Ocurre un evento en el repositorio (por ejemplo, apertura de un *Pull Request*, envío de un *Push* o eventos de monitoreo internos).
2. **Inicialización:** GitHub Actions levanta un *runner* efímero basado en el sistema operativo indicado en el archivo YAML.
3. **Ejecución:** Se procesa la alerta o tarea programada, sirviendo como base estructural para la validación automática de ramas y notificaciones al equipo.

---

## 🎓 Contexto Académico
Este laboratorio práctico sirvió para comprender que DevOps va más allá del despliegue: abarca la automatización total de tareas repetitivas y la gestión inteligente de eventos en el repositorio para optimizar los flujos de comunicación del equipo de desarrollo.
