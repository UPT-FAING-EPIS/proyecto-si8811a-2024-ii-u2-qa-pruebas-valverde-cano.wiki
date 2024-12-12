# Roadmap de TeamWebQaUPT

## Versión Actual: 1.1.31

---

## Estado del Proyecto

El proyecto `TeamWebQaUPT` se encuentra actualmente en la versión 1.1.31, enfocado en estabilizar las pruebas paralelas en diversos navegadores y en implementar nuevas funcionalidades que amplíen la utilidad del paquete en proyectos de pruebas automatizadas. Estamos trabajando activamente en la mejora de la experiencia del usuario y en la integración de herramientas avanzadas como Allure TestOps.

---

## Metas a Corto Plazo (Q4 2024)

### **1. Mejorar Pruebas Paralelas en Diversos Navegadores**
- **Descripción**: Resolver problemas de ejecución paralela en Chrome, Firefox y Edge.
- **Estado**: En progreso.
- **Acciones**:
  - Validar configuración de Selenium Grid para compatibilidad total.
  - Optimizar las pruebas parametrizadas en `pytest`.

### **2. Despliegue Automático de Resultados en Allure TestOps**
- **Descripción**: Automatizar la carga de resultados para facilitar su análisis en Allure TestOps.
- **Estado**: Planificado.
- **Acciones**:
  - Configurar integraciones entre `pytest` y Allure TestOps.
  - Agregar scripts que suban automáticamente los reportes generados.

### **3. Implementación de Nuevas Funciones**
- **Funciones Planificadas**:
  - **`validate_form_fields(driver, form_fields)`**: Validar campos de formularios y asegurar que cumplan con reglas definidas.
  - **`compare_page_content(driver, content_list)`**: Comparar el contenido de una página web con una lista esperada.
  - **`screenshot_on_error(driver, filename)`**: Capturar capturas de pantalla automáticamente cuando ocurra un error.

---

## Metas a Mediano Plazo (2025)

### **1. Compatibilidad con Nuevas Herramientas**
- Asegurar compatibilidad con navegadores emergentes y sus respectivas versiones.

### **2. Soporte Multiplataforma**
- Asegurar funcionalidad completa en entornos Windows, Linux y MacOS.

### **3. Escalabilidad**
- Adaptar el paquete para pruebas de gran escala en equipos distribuidos.

---

## Planes Actuales (Q4 2024)

### Mejoras en las Funcionalidades Existentes:
- Revisar y documentar las funciones actuales del paquete.
- Mejorar los logs para facilitar el análisis de pruebas fallidas.

### Optimización del Entorno de Desarrollo:
- Automatizar el proceso de instalación y configuración del paquete.
- Publicar guías claras para desarrolladores y testers.

### Fortalecimiento de la Comunidad:
- Fomentar contribuciones externas.
- Abrir foros para resolver dudas y compartir mejores prácticas.

---


## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo `LICENSE` para más información.
