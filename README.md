# Selenium Grid Demo - Professional Test Automation

![Selenium](https://img.shields.io/badge/Selenium-4.16.0-green)
![Node](https://img.shields.io/badge/Node.js-20.x-brightgreen)
![Docker](https://img.shields.io/badge/Docker-Required-blue)
![Mocha](https://img.shields.io/badge/Mocha-10.2.0-brown)
![License](https://img.shields.io/badge/License-MIT-yellow)

**Autor:** Alejandro Lafourcade
**Proyecto:** Reto Práctico 2 - Selenium WebDriver y Grid
**Fecha:** Enero 2026

---

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Características](#-características)
- [Arquitectura del Proyecto](#-arquitectura-del-proyecto)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Configuración de Selenium Grid](#-configuración-de-selenium-grid)
- [Ejecución de Pruebas](#-ejecución-de-pruebas)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Page Object Model](#-page-object-model)
- [Mejores Prácticas Implementadas](#-mejores-prácticas-implementadas)
- [Troubleshooting](#-troubleshooting)
- [Referencias](#-referencias)

---

## 🎯 Descripción

Este proyecto implementa un **framework de automatización de pruebas profesional** utilizando **Selenium WebDriver** conectado a **Selenium Grid** ejecutado en contenedores Docker. El proyecto demuestra las mejores prácticas de la industria en automatización QA, incluyendo:

- **Page Object Model (POM)** para mantenibilidad
- **Arquitectura escalable** con Selenium Grid
- **Pruebas paralelas** en múltiples navegadores
- **Logging y reporting** profesional
- **Manejo de errores** robusto
- **Screenshots automáticos** en fallos

### 🎬 Caso de Uso

Automatización de pruebas para el sitio **SauceDemo** (https://www.saucedemo.com/), validando:
- ✅ Login exitoso con credenciales válidas
- ✅ Navegación a página de inventario
- ✅ Interacción con carrito de compras
- ✅ Validación de elementos de UI

---

## ✨ Características

### 🏗️ Arquitectura Profesional

- **Page Object Pattern**: Separación de lógica de prueba y elementos de UI
- **Base Page**: Clase base con métodos reutilizables
- **Test Data Management**: Centralización de datos de prueba
- **Helper Utilities**: Funciones auxiliares comunes

### 🔧 Configuración Avanzada

- **Multi-Browser Support**: Chrome y Firefox
- **Docker Compose**: Grid containerizado
- **Environment Variables**: Configuración flexible
- **Timeouts Configurables**: Ajuste fino de esperas

### 📊 Reporting y Logging

- **Mochawesome Reports**: Reportes HTML elegantes
- **Winston Logger**: Logging estructurado
- **Screenshots**: Captura automática en fallos
- **Detailed Console Output**: Mensajes informativos

### 🚀 CI/CD Ready

- Listo para integración continua
- Scripts npm automatizados
- Configuración de Grid optimizada
- Ejecución paralela de tests

---

## 🏛️ Arquitectura del Proyecto

```
┌─────────────────────────────────────────────────────┐
│                  Test Suite (Mocha)                  │
│  ┌───────────────────────────────────────────────┐  │
│  │  reliable-chrome-test.spec.js                 │  │
│  └───────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│              Page Object Models                      │
│  ┌──────────────┐  ┌──────────────┐                │
│  │  LoginPage   │  │ InventoryPage│                 │
│  └──────┬───────┘  └──────┬───────┘                │
│         │                  │                         │
│         └──────────┬───────┘                        │
│                    │                                 │
│         ┌──────────▼─────────┐                     │
│         │     BasePage       │                      │
│         └────────────────────┘                      │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│         WebDriver Configuration                      │
│  ┌───────────────────────────────────────────────┐  │
│  │  webdriver-simple-config.js                   │  │
│  │  - Chrome Driver                              │  │
│  │  - Firefox Driver                             │  │
│  │  - Timeouts & Options                         │  │
│  └───────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│           Selenium Grid (Docker)                     │
│  ┌───────────────────────────────────────────────┐  │
│  │  Selenium Hub (localhost:4444)                │  │
│  │  ┌─────────────────┐  ┌─────────────────┐    │  │
│  │  │  Chrome Node    │  │  Firefox Node   │    │  │
│  │  │  (Port 7900)    │  │  (Port 7901)    │    │  │
│  │  └─────────────────┘  └─────────────────┘    │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## 📦 Requisitos Previos

### Software Requerido

| Software | Versión Mínima | Propósito |
|----------|---------------|-----------|
| **Node.js** | 18.x o superior | Runtime de JavaScript |
| **npm** | 9.x o superior | Gestor de paquetes |
| **Docker** | 20.x o superior | Contenedores para Selenium Grid |
| **Docker Compose** | 2.x o superior | Orquestación de contenedores |

### Verificar Instalación

```bash
# Verificar Node.js
node --version  # Debe mostrar v18.x o superior

# Verificar npm
npm --version   # Debe mostrar 9.x o superior

# Verificar Docker
docker --version         # Debe mostrar 20.x o superior
docker-compose --version # Debe mostrar 2.x o superior
```

---

## 🚀 Instalación

### 1. Clonar o Descargar el Proyecto

```bash
cd "reto practico 2 Alejandro Lafourcade"
```

### 2. Instalar Dependencias de Node.js

```bash
npm install
```

Esto instalará:
- `selenium-webdriver` - Cliente de Selenium para Node.js
- `mocha` - Framework de testing
- `chai` - Librería de aserciones
- `mochawesome` - Generador de reportes HTML
- `winston` - Logger profesional
- `dotenv` - Manejo de variables de entorno

### 3. Verificar Estructura de Directorios

```bash
ls -la
```

Deberías ver:
```
config/          - Configuraciones de WebDriver
tests/           - Tests y Page Objects
  ├── pages/     - Page Object Models
  ├── data/      - Datos de prueba
utils/           - Utilidades y helpers
screenshots/     - Capturas de pantalla
reports/         - Reportes de prueba
docker-compose.yml
package.json
```

---

## 🐳 Configuración de Selenium Grid

### 1. Iniciar Selenium Grid

```bash
# Iniciar Grid en segundo plano
npm run grid:up

# O directamente con docker-compose
docker-compose up -d
```

### 2. Verificar Estado del Grid

**Opción A: Línea de comandos**
```bash
npm run grid:status

# O usando curl directamente
curl http://localhost:4444/status
```

**Opción B: Interfaz Web**

Abre tu navegador y visita:
```
http://localhost:4444
```

Deberías ver la **Selenium Grid Console** mostrando:
- ✅ Selenium Hub activo
- ✅ Chrome Node conectado
- ✅ Firefox Node conectado

### 3. Ver Logs del Grid

```bash
# Ver logs de todos los servicios
docker-compose logs -f

# Ver logs solo del Hub
docker-compose logs -f selenium-hub

# Ver logs solo de Chrome
docker-compose logs -f selenium-chrome
```

### 4. Detener el Grid

```bash
# Detener Grid
npm run grid:down

# O con docker-compose
docker-compose down

# Detener y eliminar volúmenes
docker-compose down -v
```

---

## 🧪 Ejecución de Pruebas

### Ejecutar Todas las Pruebas

```bash
# Modo básico con reporte en consola
npm test

# Con reporte HTML detallado
npm run test:report
```

### Ejecutar en Navegadores Específicos

```bash
# Solo en Chrome (por defecto)
npm run test:chrome

# Solo en Firefox
npm run test:firefox
```

### Ejecución Paralela

```bash
# Ejecutar tests en paralelo para mayor velocidad
npm run test:parallel
```

### Ver Reportes

Después de ejecutar `npm run test:report`:

```bash
# Los reportes HTML se generan en:
open reports/test-report.html

# En Windows:
start reports/test-report.html

# En Linux:
xdg-open reports/test-report.html
```

---

## 📁 Estructura del Proyecto

```
selenium-grid-demo-alejandro-lafourcade/
│
├── config/
│   └── webdriver-simple-config.js      # Configuración de WebDriver
│
├── tests/
│   ├── pages/
│   │   ├── BasePage.js                 # Clase base para Page Objects
│   │   ├── LoginPage.js                # Page Object para Login
│   │   └── InventoryPage.js            # Page Object para Inventory
│   │
│   ├── data/
│   │   └── testData.js                 # Datos de prueba centralizados
│   │
│   └── reliable-chrome-test.spec.js    # Suite de tests principal
│
├── utils/
│   ├── logger.js                       # Sistema de logging
│   └── testHelpers.js                  # Funciones auxiliares
│
├── screenshots/                         # Capturas automáticas
├── reports/                            # Reportes de ejecución
├── logs/                               # Archivos de log
│
├── docker-compose.yml                  # Configuración de Selenium Grid
├── package.json                        # Dependencias y scripts
├── .gitignore                          # Archivos a ignorar en Git
├── .env.example                        # Ejemplo de variables de entorno
└── README.md                           # Este archivo
```

---

## 🎭 Page Object Model

### ¿Qué es Page Object Model?

El **Page Object Model (POM)** es un patrón de diseño que:
- ✅ Encapsula elementos y acciones de cada página
- ✅ Mejora la mantenibilidad del código
- ✅ Reduce duplicación de código
- ✅ Facilita actualizaciones cuando cambia la UI

### Jerarquía de Clases

```javascript
BasePage (Métodos comunes)
    ↓
    ├── LoginPage (Elementos y acciones de login)
    └── InventoryPage (Elementos y acciones de inventario)
```

### Ejemplo de Uso

```javascript
// En lugar de esto (sin POM):
await driver.findElement(By.id('user-name')).sendKeys('standard_user');
await driver.findElement(By.id('password')).sendKeys('secret_sauce');
await driver.findElement(By.id('login-button')).click();

// Usamos esto (con POM):
await loginPage.login('standard_user', 'secret_sauce');
```

### Beneficios Demostrados

1. **Legibilidad**: `loginPage.login()` es más claro
2. **Reutilización**: Mismo método en múltiples tests
3. **Mantenimiento**: Cambios en UI solo afectan Page Object
4. **Testabilidad**: Lógica de negocio separada de locators

---

## 🏆 Mejores Prácticas Implementadas

### 1. ✅ Configuración Centralizada

```javascript
// config/webdriver-simple-config.js
- Configuración única para todos los tests
- Soporte multi-navegador
- Timeouts configurables
- Manejo de errores robusto
```

### 2. ✅ Page Object Pattern

```javascript
// tests/pages/
- BasePage con métodos reutilizables
- LoginPage con lógica de login
- InventoryPage con validaciones
- Locators centralizados
```

### 3. ✅ Gestión de Datos de Prueba

```javascript
// tests/data/testData.js
- Usuarios de prueba definidos
- Credenciales inválidas para testing negativo
- Contenido esperado documentado
- Configuración de timeouts
```

### 4. ✅ Logging Profesional

```javascript
// utils/logger.js
- Winston para logging estructurado
- Niveles de log (info, error, debug)
- Archivos de log rotativos
- Formato consistente
```

### 5. ✅ Manejo de Screenshots

```javascript
// Automático en fallos
afterEach(async function() {
    if (this.currentTest.state === 'failed') {
        await loginPage.takeScreenshot(`FAILED-${testName}`);
    }
});
```

### 6. ✅ Esperas Explícitas

```javascript
// No hardcoded sleeps
await this.driver.wait(until.elementLocated(locator), timeout);
await this.driver.wait(until.elementIsVisible(element), timeout);
```

### 7. ✅ Assertions Descriptivas

```javascript
expect(currentUrl, 'URL should contain inventory.html')
    .to.include('inventory.html');
```

### 8. ✅ Docker para Consistencia

```yaml
# docker-compose.yml
- Grid containerizado
- Versiones específicas
- Configuración reproducible
- Fácil de escalar
```

---

## 🔍 Descripción de Tests

### Test Suite: `reliable-chrome-test.spec.js`

#### Test 1: Login Exitoso ✅

**Objetivo:** Verificar que un usuario estándar puede iniciar sesión correctamente

**Pasos:**
1. Navegar a https://www.saucedemo.com/
2. Ingresar username: `standard_user`
3. Ingresar password: `secret_sauce`
4. Hacer clic en botón de login
5. Esperar carga de página de inventario

**Validaciones:**
- ✅ URL contiene `inventory.html`
- ✅ Página de inventario está visible
- ✅ Título de página es "Products"
- ✅ Se muestran 6 productos
- ✅ Todos los elementos de UI están visibles

#### Test 2: Verificación de Productos ✅

**Objetivo:** Validar que se muestren todos los productos correctamente

**Validaciones:**
- ✅ Conteo de productos es 6
- ✅ Nombres de productos están presentes
- ✅ Producto específico "Sauce Labs Backpack" existe

#### Test 3: Funcionalidad de Carrito ✅

**Objetivo:** Verificar que se puede agregar productos al carrito

**Pasos:**
1. Verificar carrito vacío (contador = 0)
2. Agregar primer producto al carrito
3. Verificar contador aumentó a 1

---

## 🐛 Troubleshooting

### Problema: "Connection refused to Selenium Grid"

**Síntomas:**
```
Error: connect ECONNREFUSED 127.0.0.1:4444
```

**Soluciones:**
```bash
# 1. Verificar que Grid está corriendo
docker-compose ps

# 2. Verificar logs del Hub
docker-compose logs selenium-hub

# 3. Reiniciar Grid
docker-compose down && docker-compose up -d

# 4. Esperar a que Grid esté listo (puede tomar 10-30 segundos)
curl http://localhost:4444/status
```

---

### Problema: "Element not found"

**Síntomas:**
```
NoSuchElementError: Unable to locate element
```

**Soluciones:**
1. **Verificar selector:**
   ```javascript
   // Usar selectores más robustos
   By.css('[data-test="username"]')  // Mejor
   By.id('user-name')                // Bueno
   By.xpath('//input[@id="user-name"]')  // Último recurso
   ```

2. **Aumentar timeout:**
   ```javascript
   await this.waitForElement(locator, 15000); // 15 segundos
   ```

3. **Tomar screenshot para debug:**
   ```javascript
   await loginPage.takeScreenshot('debug-element-not-found');
   ```

---

### Problema: Tests lentos

**Soluciones:**

1. **Usar API para setup de datos:**
   ```javascript
   // ❌ Lento: crear datos via UI
   await loginPage.open();
   await loginPage.login();
   await createProduct();

   // ✅ Rápido: crear datos via API
   await apiClient.createProduct();
   await loginPage.open();
   ```

2. **Ejecutar en paralelo:**
   ```bash
   npm run test:parallel
   ```

3. **Reducir waits innecesarios:**
   ```javascript
   // ❌ Evitar
   await driver.sleep(5000);

   // ✅ Usar
   await this.waitForElement(locator);
   ```

---

### Problema: Docker consume mucha memoria

**Soluciones:**

1. **Limitar memoria de contenedores:**
   ```yaml
   # docker-compose.yml
   selenium-chrome:
     deploy:
       resources:
         limits:
           memory: 2G
   ```

2. **Limpiar recursos no usados:**
   ```bash
   docker system prune -a
   ```

3. **Detener Grid cuando no se use:**
   ```bash
   npm run grid:down
   ```

---

### Problema: "Platform mismatch" en Mac M1/M2

**Síntomas:**
```
WARNING: The requested image's platform (linux/amd64) does not match
```

**Solución:**
Ya está configurado en `docker-compose.yml`:
```yaml
platform: linux/amd64
```

Si persiste:
```bash
export DOCKER_DEFAULT_PLATFORM=linux/amd64
docker-compose up -d
```

---

## 📚 Referencias

### Documentación Oficial

- [Selenium WebDriver](https://www.selenium.dev/documentation/webdriver/)
- [Selenium Grid](https://www.selenium.dev/documentation/grid/)
- [Mocha Testing Framework](https://mochajs.org/)
- [Chai Assertions](https://www.chaijs.com/)
- [Docker Compose](https://docs.docker.com/compose/)

### Mejores Prácticas

- [Page Object Model Pattern](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)
- [Selenium Best Practices](https://www.selenium.dev/documentation/test_practices/)
- [Test Automation Patterns](https://testautomationpatterns.org/)

### Recursos de Aprendizaje

- [SauceDemo - Test Site](https://www.saucedemo.com/)
- [Selenium Grid Architecture](https://www.selenium.dev/documentation/grid/architecture/)

---

## 📝 Notas del Autor

### Decisiones de Diseño

1. **Page Object Pattern**: Elegido para mantenibilidad y escalabilidad
2. **Chai vs Assert**: Chai ofrece sintaxis más expresiva
3. **Winston Logger**: Logger profesional para entornos enterprise
4. **Docker para Grid**: Reproducibilidad y facilidad de setup

### Mejoras Futuras

- [ ] Integración con CI/CD (GitHub Actions)
- [ ] Tests paralelos por navegador
- [ ] Integración con Allure Reports
- [ ] Tests de performance con k6
- [ ] API testing complementario
- [ ] Visual regression con Percy

### Contacto

**Alejandro Lafourcade**
Especialista en QA Automation

---

## 📄 Licencia

MIT License - Libre para uso educativo y comercial

---

## 🙏 Agradecimientos

Proyecto desarrollado como parte del Diplomado en Automatización de Pruebas.

---

**¡Gracias por revisar este proyecto!** 🚀

Si tienes preguntas o sugerencias, no dudes en contactar.

---

*Última actualización: Enero 2026*
*Versión: 1.0.0*
