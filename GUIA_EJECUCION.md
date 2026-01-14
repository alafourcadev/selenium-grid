# GUÍA DE EJECUCIÓN Y CAPTURA DE EVIDENCIAS

## 📋 PASO A PASO PARA EJECUTAR EL PROYECTO

### 1. Verificar Requisitos Previos

Asegúrate de tener instalado:
- Node.js (versión 18 o superior)
- Docker Desktop (corriendo)

```bash
# Verificar instalaciones
node --version
docker --version
docker-compose --version
```

### 2. Abrir el Proyecto en VS Code

```bash
cd "/Users/adrianatrocherobles/Mis cosas/Documents/Personal/diplomado/reto practico 2 Alejandro Lafourcade"
code .
```

### 3. Instalar Dependencias (si aún no están instaladas)

```bash
npm install
```

### 4. Iniciar Selenium Grid

```bash
npm run grid:up
```

Espera aproximadamente 15-30 segundos para que el Grid esté completamente listo.

### 5. Verificar que Selenium Grid esté Activo

Abre tu navegador y visita:
```
http://localhost:4444
```

Deberías ver la consola de Selenium Grid mostrando:
- Hub activo
- Chrome Node disponible
- Firefox Node disponible

### 6. Ejecutar las Pruebas

```bash
npm test
```

Las pruebas se ejecutarán y verás la salida en la consola con mensajes en español.

### 7. Detener Selenium Grid (al finalizar)

```bash
npm run grid:down
```

---

## 📸 GUÍA DE CAPTURAS DE PANTALLA PARA EL DOCUMENTO

### CAPTURA 1: Estructura del Proyecto en VS Code
**Ubicación en documento:** Página 4

**Cómo tomar:**
1. Abre el proyecto en VS Code con `code .`
2. En el panel izquierdo (Explorer), expande las carpetas principales:
   - config/
   - tests/
   - utils/
3. Asegúrate de que se vean los archivos principales
4. Toma captura de pantalla (Cmd+Shift+4 en Mac / Windows+Shift+S en Windows)

**Qué debe mostrar:**
- Panel izquierdo con estructura de carpetas
- Archivos principales visibles
- docker-compose.yml, package.json, README.md

---

### CAPTURA 2: Código de Configuración de WebDriver
**Ubicación en documento:** Página 5

**Cómo tomar:**
1. En VS Code, abre el archivo: `config/webdriver-simple-config.js`
2. Asegúrate de que se vea la función `createChromeDriver()` (líneas 39-63)
3. Toma captura de pantalla mostrando el código

**Qué debe mostrar:**
- Función `createChromeDriver()`
- Conexión a Selenium Grid
- Configuración de timeouts

---

### CAPTURA 3: Selenium Grid UI (Consola Web)
**Ubicación en documento:** Página 6

**Cómo tomar:**
1. Asegúrate de que Selenium Grid esté corriendo (`npm run grid:up`)
2. Abre tu navegador y ve a `http://localhost:4444`
3. Espera a que cargue completamente la interfaz
4. Toma captura de pantalla de toda la página

**Qué debe mostrar:**
- Hub activo (indicador verde)
- Chrome Node: 1 disponible
- Firefox Node: 1 disponible
- Sessions: 0 (si no hay pruebas corriendo)
- Gráficos de disponibilidad

---

### CAPTURA 4: Consola Durante Ejecución de Pruebas
**Ubicación en documento:** Página 7

**Cómo tomar:**
1. Abre una terminal en el proyecto
2. Ejecuta `npm test`
3. Mientras las pruebas se están ejecutando (cuando veas mensajes como "📝 Paso 1: Navegar a página de login"), toma la captura
4. Toma captura de pantalla de la terminal

**Qué debe mostrar:**
- Mensaje "🚀 === INICIANDO SUITE DE PRUEBAS ==="
- "🔧 Inicializando Chrome WebDriver..."
- "✅ Chrome WebDriver inicializado exitosamente"
- "📝 PRUEBA: Login Exitoso con Usuario Estándar"
- Mensajes de los pasos ejecutándose

---

### CAPTURA 5: Resultados Finales de las Pruebas
**Ubicación en documento:** Página 8

**Cómo tomar:**
1. Después de que `npm test` termine de ejecutarse
2. Desplázate al final de la salida de la consola
3. Toma captura del resumen final

**Qué debe mostrar:**
- "SauceDemo - Suite de Pruebas de Login usando Selenium Grid"
- Lista de pruebas con símbolos ✓
- "Debe iniciar sesión exitosamente..." ✓
- "Debe mostrar la cantidad correcta de productos..." ✓
- "Debe poder agregar producto al carrito" ✓
- "Debe poder abrir el menú hamburguesa" ✓
- Resumen: "4 passing (Xs)"
- "🏁 === SUITE DE PRUEBAS FINALIZADA ==="

---

## 🎯 TIPS PARA BUENAS CAPTURAS

1. **Pantalla completa**: Usa pantalla completa o maximiza las ventanas
2. **Resolución clara**: Asegúrate de que el texto sea legible
3. **Sin distracciones**: Cierra pestañas o ventanas innecesarias
4. **Iluminación**: Si tomas foto de pantalla, asegura buena iluminación
5. **Formato**: Preferiblemente PNG para mejor calidad

---

## ⚠️ SOLUCIÓN DE PROBLEMAS COMUNES

### Error: "Connection refused to Selenium Grid"
```bash
# Reiniciar Grid
npm run grid:down
npm run grid:up
# Esperar 30 segundos
npm test
```

### Error: "Cannot find module"
```bash
# Reinstalar dependencias
rm -rf node_modules package-lock.json
npm install
```

### Grid no arranca
```bash
# Verificar que Docker esté corriendo
docker ps
# Si no hay contenedores, reiniciar Docker Desktop
```

---

## 📝 RESUMEN DE COMANDOS

```bash
# 1. Navegar al proyecto
cd "/Users/adrianatrocherobles/Mis cosas/Documents/Personal/diplomado/reto practico 2 Alejandro Lafourcade"

# 2. Abrir VS Code
code .

# 3. Instalar dependencias (solo primera vez)
npm install

# 4. Iniciar Selenium Grid
npm run grid:up

# 5. Verificar Grid en navegador
# Abrir: http://localhost:4444

# 6. Ejecutar pruebas
npm test

# 7. Detener Grid
npm run grid:down
```

---

## ✅ CHECKLIST DE CAPTURAS

- [ ] Captura 1: Estructura en VS Code
- [ ] Captura 2: Código de webdriver-simple-config.js
- [ ] Captura 3: Selenium Grid UI en navegador
- [ ] Captura 4: Consola durante ejecución
- [ ] Captura 5: Resultados finales

---

**¡Listo para ejecutar y documentar!** 🚀
