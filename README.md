# 📚 Taller Módulo 1: Fundamentos de Git y CI/CD

## 🎯 Objetivo General

Aprender a utilizar Git para gestionar versiones de código, trabajar con ramas, crear Pull Requests y automatizar procesos de integración y despliegue continuo (CI/CD) usando GitHub Actions.

## 📋 Contenido del Taller

### 1️⃣ Inicialización y Conexión
### 2️⃣ Gestión de Ramas y Pull Requests
### 3️⃣ Integración y Despliegue Continuos (CI/CD)

---

## 🚀 Parte 1: Inicialización y Conexión

### Paso 1: Crear el Repositorio Local

Git ya está inicializado en esta carpeta. Verifica con:

```bash
git status
```

**Resultado esperado:**
```
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .github/
        home.html
        styles.css
        login.html
        listadoUsuarios.html
```

### Paso 2: Configurar Git (Primera vez)

Si es la primera vez que usas Git, configura tu usuario:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@ejemplo.com"
```

Verifica la configuración:

```bash
git config --global user.name
git config --global user.email
```

### Paso 3: Agregar los Archivos al Staging

```bash
git add .
```

Verifica que los archivos están en staging:

```bash
git status
```

**Resultado esperado:**
```
On branch master

Initial commit

Changes to be committed:
  (use "rm --cached <file>..." to unstage)
        new file:   .github/workflows/main.yml
        new file:   home.html
        new file:   styles.css
        new file:   login.html
        new file:   listadoUsuarios.html
```

### Paso 4: Hacer el Primer Commit

```bash
git commit -m "feat: inicialización del proyecto - agregar archivos base"
```

**Resultado esperado:**
```
[master (root-commit) abc1234] feat: inicialización del proyecto - agregar archivos base
 5 files changed, 300 insertions(+)
 create mode 100644 .github/workflows/main.yml
 ...
```

### Paso 5: Crear Repositorio en GitHub

1. Ve a [GitHub](https://github.com)
2. Haz clic en el **"+"** en la esquina superior derecha
3. Selecciona **"New repository"**
4. Nombre: `taller-git-cicd`
5. Descripción: `Taller de Git y CI/CD - Módulo 1`
6. Selecciona **"Public"** (para que todos puedan verlo)
7. **NO** inicialices con README, .gitignore o licencia
8. Haz clic en **"Create repository"**

### Paso 6: Conectar el Repositorio Local con GitHub

Después de crear el repositorio en GitHub, copiarás los comandos que te muestra. Serán algo como esto:

```bash
git branch -M main
git remote add origin https://github.com/TU_USUARIO/taller-git-cicd.git
git push -u origin main
```

**Explicación:**
- `git branch -M main` → Renombra la rama a "main" (estándar moderno)
- `git remote add origin ...` → Conecta tu repositorio local con GitHub
- `git push -u origin main` → Sube los commits a GitHub

Ejecuta estos comandos:

```bash
git branch -M main
git remote add origin https://github.com/TU_USUARIO/taller-git-cicd.git
git push -u origin main
```

**Resultado esperado:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 850 bytes | 850.00 KiB/s, done.

To https://github.com/TU_USUARIO/taller-git-cicd.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

✅ **¡Completado! Tu repositorio está en GitHub.**

---

## 🌿 Parte 2: Gestión de Ramas y Pull Requests

### 2.1 Rama "formulario" - Login

#### Paso 1: Crear la rama "formulario"

```bash
git checkout -b formulario
```

**Resultado esperado:**
```
Switched to a new branch 'formulario'
```

#### Paso 2: Verificar que el archivo login.html existe

El archivo `login.html` ya está creado en la carpeta. Verifica:

```bash
ls -la login.html
```

Si NO existe, créalo basándote en los ejemplos de esta carpeta.

#### Paso 3: Agregar el archivo al staging

```bash
git add login.html
```

#### Paso 4: Commit de la rama formulario

```bash
git commit -m "feat(formulario): implementar vista de login con campos usuario y contraseña"
```

#### Paso 5: Subir la rama a GitHub

```bash
git push -u origin formulario
```

**Resultado esperado:**
```
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 8 bytes
Writing objects: 100% (3/3), 280 bytes | 280.00 KiB/s, done.

To https://github.com/TU_USUARIO/taller-git-cicd.git
 * [new branch]      formulario -> formulario
Branch 'formulario' set up to track remote branch 'origin/formulario'.
```

#### Paso 6: Crear un Pull Request (PR) en GitHub

1. Ve a tu repositorio en GitHub
2. Verás un mensaje que dice "formulario had recent pushes" con un botón **"Compare & pull request"**
3. Haz clic en **"Compare & pull request"**
4. **Título del PR:** `feat: implementación de formulario de login`
5. **Descripción del PR:**
   ```
   ## Descripción
   Implementación de la vista de login para el sistema.
   
   ## Cambios realizados
   - ✅ Creado archivo login.html
   - ✅ Formulario con campos Usuario y Contraseña
   - ✅ Estilos CSS responsivos
   - ✅ Validación básica de formulario
   
   ## Tipo de cambio
   - [x] Nueva funcionalidad
   - [ ] Corrección de bug
   - [ ] Cambio de documentación
   
   ## Checklist
   - [x] El código sigue los estándares del proyecto
   - [x] He revisado mi propio código
   - [x] He añadido comentarios donde es necesario
   
   **Captura de pantalla del formulario:**
   [Aquí puedes insertar una captura de pantalla]
   ```

6. Haz clic en **"Create pull request"**

#### Paso 7: Fusionar el PR con main

1. En la página del PR, haz clic en **"Merge pull request"**
2. Selecciona **"Confirm merge"**
3. Opcionalmente, haz clic en **"Delete branch"** para limpiar

#### Paso 8: Actualizar tu rama main local

```bash
git checkout main
git pull origin main
```

**Resultado esperado:**
```
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```

✅ **¡Completado! La rama formulario está fusionada en main.**

---

### 2.2 Rama "lista-usuarios" - Listado de Usuarios

Repite los pasos anteriores pero con:

- **Nombre de rama:** `lista-usuarios`
- **Archivo:** `listadoUsuarios.html`
- **Título del PR:** `feat: implementación de listado de usuarios`
- **Descripción del PR:**
   ```
   ## Descripción
   Implementación de la vista de listado de usuarios con tabla interactiva.
   
   ## Cambios realizados
   - ✅ Creado archivo listadoUsuarios.html
   - ✅ Tabla de usuarios con datos de ejemplo
   - ✅ Botones de acción (Editar, Eliminar)
   - ✅ Estadísticas de usuarios activos/inactivos
   - ✅ Búsqueda y filtrado responsive
   
   ## Tipo de cambio
   - [x] Nueva funcionalidad
   - [ ] Corrección de bug
   - [ ] Cambio de documentación
   
   ## Checklist
   - [x] El código sigue los estándares del proyecto
   - [x] He revisado mi propio código
   - [x] He añadido comentarios donde es necesario
   ```

#### Comandos rápidos para lista-usuarios:

```bash
# 1. Asegúrate de estar en main
git checkout main
git pull origin main

# 2. Crear rama
git checkout -b lista-usuarios

# 3. Agregar archivos
git add listadoUsuarios.html

# 4. Commit
git commit -m "feat(lista-usuarios): implementar vista de gestión de usuarios"

# 5. Push
git push -u origin lista-usuarios

# Luego crea el PR en GitHub y fusiona
```

✅ **¡Completado! Ambas ramas están fusionadas en main.**

---

## ⚙️ Parte 3: Integración y Despliegue Continuos (CI/CD)

### ¿Qué es CI/CD?

- **CI (Integración Continua):** Automatizar pruebas cada vez que se hace un push
- **CD (Despliegue Continuo):** Automatizar el despliegue del código a producción

### Archivo de Configuración: `.github/workflows/main.yml`

Este archivo ya está creado y contiene:

**3 Jobs (tareas):**

1. **Integration (CI)** 🔍
   - Verifica que `home.html` existe
   - Verifica que `styles.css` existe
   - Valida el contenido de los archivos
   - Genera reporte de éxito

2. **Deployment (CD)** 🚀
   - Se ejecuta solo después que CI sea exitoso
   - Se ejecuta solo en pushes a `main`
   - Compila y prepara artefactos
   - Simula despliegue a Staging
   - Muestra mensaje: "Artefactos listos para el despliegue en el entorno de Staging"

3. **Notification** 📧
   - Muestra estado final del workflow

### Cómo Funciona

Cada vez que hagas un **push a main**, GitHub Actions automáticamente:

1. ✅ Verifica que los archivos necesarios existan
2. ✅ Compila los activos
3. ✅ Simula el despliegue a Staging
4. ✅ Notifica si fue exitoso o falló

### Ver el Workflow en Ejecución

1. Ve a tu repositorio en GitHub
2. Haz clic en la pestaña **"Actions"**
3. Verás un listado de workflows ejecutados
4. Haz clic en uno para ver los detalles

**Deberías ver algo como:**
```
✓ CI (Integración Continua) - COMPLETADO
  ✓ Descargar código del repositorio
  ✓ Verificar existencia de home.html
  ✓ Verificar existencia de styles.css
  ✓ Validar contenido de home.html
  ✓ Listar archivos HTML y CSS del proyecto
  ✓ Generar reporte de Integración Continua

✓ CD (Despliegue Continuo) - COMPLETADO
  ✓ Descargar código del repositorio
  ✓ Compilar y preparar activos
  ✓ Crear estructura de distribución
  ✓ Listar artefactos preparados para despliegue
  ✓ Simular despliegue a entorno Staging
  ✓ Generar resumen de despliegue
```

---

## 📊 Resumen de Comandos Git Importantes

```bash
# BÁSICOS
git status                          # Ver estado actual
git log                             # Ver historial de commits
git config --global user.name "X"   # Configurar usuario

# RAMAS
git branch                          # Listar ramas locales
git branch -a                       # Listar todas las ramas (local + remoto)
git branch -M main                  # Renombrar rama a "main"
git checkout -b nombre-rama         # Crear y cambiar a nueva rama
git checkout nombre-rama            # Cambiar de rama
git push -u origin nombre-rama      # Subir rama a GitHub

# COMMITS
git add .                           # Agregar todos los cambios
git add archivo.html                # Agregar un archivo específico
git commit -m "mensaje"             # Crear commit con mensaje
git push                            # Subir cambios a GitHub

# REMOTO
git remote add origin URL           # Conectar con repositorio remoto
git pull origin main                # Descargar cambios desde GitHub
git push origin main                # Subir cambios a GitHub

# FUSIONES (Merge)
git merge nombre-rama               # Fusionar rama en la actual
```

---

## 📝 Estándares de Commits

Usa este formato para tus mensajes de commit:

```
<tipo>(<alcance>): <descripción>

<cuerpo opcional>

<pie opcional>
```

**Tipos válidos:**
- `feat` - Nueva característica
- `fix` - Corrección de bug
- `docs` - Cambios en documentación
- `style` - Cambios de formato (no de código)
- `refactor` - Refactorización de código
- `test` - Agregar tests
- `chore` - Tareas de mantenimiento

**Ejemplos:**
```
feat(formulario): implementar vista de login
fix(login): corregir validación de correo
docs: actualizar README con instrucciones
```

---

## ✅ Checklist Final del Taller

- [ ] ✅ Creado repositorio local con Git
- [ ] ✅ Creado repositorio en GitHub
- [ ] ✅ Conectado repositorio local con GitHub
- [ ] ✅ Subidos archivos iniciales a main
- [ ] ✅ Creada rama `formulario` con login.html
- [ ] ✅ Creado Pull Request para formulario
- [ ] ✅ Fusionado PR de formulario en main
- [ ] ✅ Creada rama `lista-usuarios` con listadoUsuarios.html
- [ ] ✅ Creado Pull Request para lista-usuarios
- [ ] ✅ Fusionado PR de lista-usuarios en main
- [ ] ✅ Verificado que GitHub Actions se ejecuta en cada push a main
- [ ] ✅ Confirmado que CI verifica la existencia de archivos
- [ ] ✅ Confirmado que CD muestra mensaje de "Artefactos listos para Staging"

---

## 🎓 Conceptos Aprendidos

### Git
- Inicializar repositorio con `git init`
- Hacer commits con `git commit`
- Crear y cambiar ramas con `git branch` y `git checkout`
- Subir cambios con `git push`
- Conectar con repositorio remoto con `git remote add`

### GitHub
- Crear repositorio remoto
- Crear Pull Requests
- Fusionar (merge) cambios
- Usar GitHub Actions para CI/CD

### CI/CD
- Automatizar pruebas (CI)
- Automatizar despliegues (CD)
- Usar workflows en GitHub Actions
- Verificar archivos con scripts bash

---

## 📚 Recursos Adicionales

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com)
- [GitHub Actions](https://github.com/features/actions)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

## 💡 Tips y Trucos

### Ver cambios antes de commitear
```bash
git diff
```

### Ver commits de una rama
```bash
git log --oneline
```

### Deshacer último commit (sin perder cambios)
```bash
git reset --soft HEAD~1
```

### Cambiar mensaje del último commit
```bash
git commit --amend -m "nuevo mensaje"
```

### Ver qué hace cada comando
```bash
git comando --help
```

---

## 🤔 Preguntas Frecuentes

**P: ¿Qué hago si cometí un error en el commit?**
R: Usa `git reset --soft HEAD~1` para deshacer el commit sin perder cambios, luego corrige y vuelve a commitear.

**P: ¿Cómo actualizo mi rama local con los cambios de main?**
R: Haz `git checkout main`, `git pull origin main`, luego vuelve a tu rama con `git checkout mi-rama` y `git merge main`.

**P: ¿El workflow de CI/CD se ejecuta automáticamente?**
R: Sí, se ejecuta automáticamente cuando haces un push a main o abres un PR.

---

## 📞 Contacto y Soporte

Si tienes dudas sobre el taller, consulta:
1. La documentación oficial de Git
2. La documentación oficial de GitHub
3. Abre un issue en tu repositorio
4. Revisa los logs de GitHub Actions

---

**¡Felicidades! Completaste el Taller Módulo 1: Fundamentos de Git y CI/CD** 🎉

Ahora estás listo para:
- ✅ Usar Git en proyectos reales
- ✅ Colaborar en equipos con GitHub
- ✅ Automatizar procesos con CI/CD
- ✅ Desplegar código a producción automáticamente

**¡Adelante con el siguiente módulo!** 🚀
