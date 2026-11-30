# Registro de pruebas web · Rutas Seguras

**Responsable de la ejecución:** Chris Bugman
**Qué se probó:** el panel web administrativo (`web-admin`), con el admin de plataforma y los admins de colegio.
**Navegadores** (los motores que instala Playwright):
- Chromium 159.0.8154.6 (Chrome / Edge);
- Firefox 159.0;
- WebKit 27.2 (Safari).

**Herramientas:**
- **Playwright 1.56.1:** recorre el panel como una persona (abre páginas, escribe, hace clic y verifica lo que aparece).
- **@axe-core/playwright 4.11.0** (axe-core 4.11.4): revisa la accesibilidad según WCAG 2.1 A y AA.
- **Lighthouse 12.8.2:** mide rendimiento, accesibilidad, buenas prácticas y SEO.
- **Testing Library:** `@testing-library/angular` 19.6.0, `@testing-library/jest-dom` 6.9.1 y `@testing-library/user-event` 14.6.1, sobre Vitest.

**Datos:** base armada con los scripts `01_creacion_tablas.sql`, `02_usuarios_y_roles.sql` y `03_datos_prueba.sql`, con dos colegios de Huechuraba y una contraseña común para todas las cuentas de prueba. Antes de cada corrida completa se restaura la base desde `db_pruebas_original.sqlite3`.
- Admin de plataforma: `admin@rutasseguras.cl`.
- Colegio San Francisco Javier (plan Avanzado, 2 sedes): `admin.sanfjavier@example.com`.
- Colegio Pumahue (plan Básico): `admin.pumahue@example.com`.

**Ambiente:**
- backend Django con el servidor de desarrollo (`runserver`);
- servicio de mapas `node backend/api.js`;
- panel en `ng serve` (puerto 4200) para Playwright y Axe;
- versión de producción (`ng build`) servida en el puerto 4300 para Lighthouse.

**Evidencias:** en esta carpeta (`Evidencias Web/<tema>/<prueba>_<fecha_hora>/`). Cada carpeta tiene una captura por navegador y por paso (`chromium_…png`, `firefox_…png`, `webkit_…png`).

**Cómo se ejecutan:** `cd pruebas_uso/web` y luego `npx playwright test` (ver la sección 5).

---

## 1. Resultados de Playwright

Última ejecución completa: 28/11/2026 19:43, en Chromium, Firefox y WebKit. Resultado: **87 de 87 aprobadas** (29 pruebas × 3 navegadores), sin reintentos ni fallos, en 11 min 42 s.

| ID | Prueba | Archivo | Fecha | Resultado | Evidencia |
|---|---|---|---|---|---|
| WEB-LOG-01 | Inicio de sesión del admin de plataforma (ve el selector de colegio) | `01_sesion.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `01_sesion/WEB-LOG-01_2026-11-28_1943` |
| WEB-LOG-02 | Inicio de sesión del admin de colegio (ve su colegio y no el selector) | `01_sesion.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `01_sesion/WEB-LOG-02_2026-11-28_1943` |
| WEB-LOG-03 | Contraseña incorrecta: muestra un error y no entra | `01_sesion.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `01_sesion/WEB-LOG-03_2026-11-28_1943` |
| WEB-LOG-04 | Cerrar sesión vuelve a `/login`, y después `/dashboard` ya no abre | `01_sesion.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `01_sesion/WEB-LOG-04_2026-11-28_1943` |
| WEB-LOG-05 | Entrar a `/dashboard` sin sesión redirige al login | `01_sesion.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `01_sesion/WEB-LOG-05_2026-11-28_1943` |
| WEB-LOG-06 | Correo inválido: aparece "Ingresa un correo electrónico válido" | `01_sesion.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `01_sesion/WEB-LOG-06_2026-11-28_1943` |
| WEB-COL-01 | Lista de colegios (admin de plataforma) | `02_colegios.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada en los 3 navegadores | `02_colegios/WEB-COL-01_2026-11-28_1943` |
| WEB-COL-02 | Crear un colegio con dirección buscada en el mapa | `02_colegios.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Sale "Colegio creado exitosamente" y el colegio aparece en la lista | `02_colegios/WEB-COL-02_2026-11-28_1943` |
| WEB-COL-03 | Editar el colegio y cambiarle el plan | `02_colegios.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Al volver a abrirlo, el cambio quedó guardado | `02_colegios/WEB-COL-03_2026-11-28_1943` |
| WEB-COL-04 | No se puede repetir el RBD | `02_colegios.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Mensaje: "Ya existe un colegio con este RBD." | `02_colegios/WEB-COL-04_2026-11-28_1943` |
| WEB-COL-05 | Campos obligatorios vacíos | `02_colegios.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Mensaje: "Debe ingresar un nombre para el colegio." | `02_colegios/WEB-COL-05_2026-11-28_1943` |
| WEB-EST-01 | Habilitar el par RUT del apoderado y RUT del hijo | `03_estudiantes.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. El hijo aparece en "Estudiantes habilitados" | `03_estudiantes/WEB-EST-01_2026-11-28_1943` |
| WEB-EST-02 | Ventana "¿Es el apoderado correcto?": "Revisar" no guarda | `03_estudiantes.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. La captura `2_no_guardado` quedó con la lista cargando; que el alumno no se guardó lo confirma WEB-EST-03, que lo registró después con el mismo RUT sin rechazo por duplicado | `03_estudiantes/WEB-EST-02_2026-11-28_1943` |
| WEB-EST-03 | Ventana "¿Es el apoderado correcto?": "Sí, es correcto" guarda | `03_estudiantes.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. El estudiante aparece en la lista | `03_estudiantes/WEB-EST-03_2026-11-28_1943` |
| WEB-EST-04 | Editar al estudiante | `03_estudiantes.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `03_estudiantes/WEB-EST-04_2026-11-28_1943` |
| WEB-EST-05 | Desactivar al estudiante: sale de la lista y queda en la Papelera | `03_estudiantes.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `03_estudiantes/WEB-EST-05_2026-11-28_1943` |
| WEB-EST-06 | RUT del estudiante con dígito verificador incorrecto | `03_estudiantes.spec.ts` | 28/11/2026 19:43 | ⚠️ Aprobada con defecto: no se guarda, pero el mensaje solo dice "Error al registrar el estudiante." Ver D-W01 y O-W03 | `03_estudiantes/WEB-EST-06_2026-11-28_1943` |
| WEB-CON-01 | La licencia solo ofrece Clase A1 (antigua) y Clase A3 | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `04_conductores_furgones/WEB-CON-01_2026-11-28_1943` |
| WEB-CON-02 | Crear un conductor | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Aparece en la lista con su RUT | `04_conductores_furgones/WEB-CON-02_2026-11-28_1943` |
| WEB-CON-03 | RUT ya usado por una apoderada | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ⚠️ Aprobada con defecto: no se guarda, pero el mensaje solo dice "Error al registrar el conductor." Ver D-W01 | `04_conductores_furgones/WEB-CON-03_2026-11-28_1943` |
| WEB-CON-04 | RUT con dígito verificador incorrecto | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ⚠️ Aprobada con defecto: mismo mensaje genérico. Ver D-W01 | `04_conductores_furgones/WEB-CON-04_2026-11-28_1943` |
| WEB-CON-05 | Correo inválido: muestra el error y el botón queda deshabilitado | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `04_conductores_furgones/WEB-CON-05_2026-11-28_1943` |
| WEB-FUR-01 | Crear un furgón | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `04_conductores_furgones/WEB-FUR-01_2026-11-28_1943` |
| WEB-FUR-02 | No se puede repetir la patente | `04_conductores_furgones.spec.ts` | 28/11/2026 19:43 | ⚠️ Aprobada con observación: no se guarda, pero el mensaje sale en inglés. Ver D-W02 | `04_conductores_furgones/WEB-FUR-02_2026-11-28_1943` |
| WEB-RUT-01 | Crear una ruta de ida con sede, conductor, furgón y 2 estudiantes | `05_rutas.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `05_rutas/WEB-RUT-01_2026-11-28_1943` |
| WEB-RUT-02 | Crear una ruta de vuelta (la sede pasa a ser el "Origen automático") | `05_rutas.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada | `05_rutas/WEB-RUT-02_2026-11-28_1943` |
| WEB-RUT-03 | El formulario solo muestra los estudiantes de la sede elegida | `05_rutas.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Con la Sede Principal aparecen sus 6 estudiantes; con la Sede B, que no tiene estudiantes, aparece "No hay estudiantes disponibles" | `05_rutas/WEB-RUT-03_2026-11-28_1943` |
| WEB-RUT-04 | Campos obligatorios vacíos | `05_rutas.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Mensaje: "Completa todos los campos obligatorios…" | `05_rutas/WEB-RUT-04_2026-11-28_1943` |
| WEB-RUT-05 | Un furgón tiene un solo conductor: Daniela con el furgón de Felipe | `05_rutas.spec.ts` | 28/11/2026 19:43 | ✅ Aprobada. Mensaje: "El furgón QAAC23 ya lo maneja Felipe Andrés González Muñoz en la ruta 'Ruta 01 – Ida al colegio'. Un furgón solo puede tener un conductor…" | `05_rutas/WEB-RUT-05_2026-11-28_1943` |

**Distintos navegadores:** ninguna prueba falló en un solo navegador. Las 29 pruebas dieron el mismo resultado en Chromium, Firefox y WebKit.

---

## 2. Accesibilidad con Axe

Se analizaron 21 pantallas en Chromium, con las normas WCAG 2.1 A y AA (`06_accesibilidad.spec.ts`):
- el login;
- las 18 pantallas del admin de colegio (listas y formularios);
- las 2 de colegios del admin de plataforma.

Ninguna regla dio resultado *moderate* ni *minor*.

| Gravedad | Reglas incumplidas (contadas por pantalla) | Pantallas afectadas |
|---|---|---|
| Critical | 3 | `/estudiantes`, `/estudiantes/nuevo`, `/colegios/nuevo` |
| Serious | 13 | 13 de 21 |
| Moderate | 0 | — |
| Minor | 0 | — |

| Regla | Gravedad | Qué pide | Elementos | Detalle |
|---|---|---|---|---|
| `select-name` | critical | Cada lista desplegable debe tener un nombre accesible | 6 | Los `<select>` de Región y Comuna del selector de ubicación, el de Plan del colegio y el filtro de la lista de estudiantes tienen un texto visible, pero no está asociado al campo. Ver O-W02 |
| `color-contrast` | serious | El texto debe tener un contraste mínimo de 4,5:1 | 42 | Es el gris de los subtítulos y textos de ayuda (`#6b7c79`): sobre blanco tiene 4,38:1 y sobre el fondo `#f7faf9`, 4,17:1. Está cerca del mínimo, pero no lo alcanza. Ver O-W01 |

Las pantallas que pasaron sin observaciones son estas: `/mi-colegio`, `/apoderados/nuevo`, `/apoderados/ruts-habilitados`, `/conductores/nuevo`, `/delegados`, `/reportes`, `/papelera` y `/colegios`.

**Evidencia:** `06_accesibilidad/resumen_axe.md` y un JSON por pantalla en `06_accesibilidad/json/`.

---

## 3. Rendimiento con Lighthouse

Se midió la **versión de producción** (`ng build`, servida con compresión gzip en el puerto 4300), en modo escritorio y con la red y la CPU simuladas.
- El login se midió sin sesión.
- Las demás pantallas se midieron con la sesión del admin de colegio iniciada en el mismo navegador.

**Importante:** el backend es el **servidor de desarrollo de Django** (`runserver`), no un servidor de producción. Los tiempos que dependen de la API serían mejores en un servidor real.

| Pantalla | Performance | Accessibility | Best Practices | SEO | FCP | LCP |
|---|---|---|---|---|---|---|
| `/login` | 67 | 91 | 100 | 82 | 2,2 s | 2,4 s |
| `/dashboard` | 87 | 91 | 100 | 82 | 0,7 s | 0,7 s |
| `/estudiantes` | 77 | 91 | 100 | 82 | 0,7 s | 0,7 s |
| `/rutas` | 78 | 91 | 100 | 82 | 0,7 s | 0,7 s |

- El **login** fue la primera medición y se hizo sin nada en la caché del navegador, por eso tarda más (2,2 s). Las pantallas siguientes reutilizan los archivos ya descargados.
- **Performance:**
  - en el login, el tiempo de bloqueo fue de 240 ms;
  - en `/estudiantes`, fue de 530 ms y se debe al JavaScript del panel y del mapa.
- **Accessibility (91):** baja por el mismo contraste que detectó Axe (O-W01).
- **SEO (82):**
  - falta la etiqueta `meta description`;
  - falta un `robots.txt` válido.
  
  Es un panel interno que no necesita aparecer en buscadores, así que no se considera un problema. Ver O-W04.

**Evidencia:** en `07_lighthouse/` está el informe HTML y JSON de cada pantalla, además de `resumen_lighthouse.md`.

---

## 4. Pruebas de componentes con Testing Library

Se agregaron 6 pruebas que usan el formulario como lo haría una persona: escriben en los campos, hacen clic y buscan el texto en pantalla.

| ID | Prueba | Archivo | Resultado |
|---|---|---|---|
| WEB-TL-01 | Login: un correo inválido muestra "Ingresa un correo electrónico válido" | `web-admin/src/app/features/auth/login/login.component.tl.spec.ts` | ✅ Aprobada |
| WEB-TL-02 | Login: dejar la contraseña vacía muestra "Ingresa tu contraseña" | mismo archivo | ✅ Aprobada |
| WEB-TL-03 | Login: con credenciales incorrectas muestra "Credenciales inválidas…" | mismo archivo | ✅ Aprobada |
| WEB-TL-04 | Conductor: un RUT con formato incorrecto muestra "Ingresa un RUT válido (ej: 12345678-K)." | `web-admin/src/app/features/conductor/conductor-form/conductor-form.component.tl.spec.ts` | ✅ Aprobada |
| WEB-TL-05 | Conductor: solo ofrece las licencias A1 y A3 | mismo archivo | ✅ Aprobada |
| WEB-TL-06 | Conductor: con el formulario vacío no se puede guardar | mismo archivo | ✅ Aprobada |

**Última ejecución completa** de `npm test` en `web-admin`, el 28/11/2026 a las 19:25:
- **25 de 25 pruebas aprobadas**, en 9 archivos;
- son las 19 que ya existían más las 6 nuevas.

---

## 5. Defectos encontrados

### D-W01 · Al rechazar un RUT, la web no dice el motivo
- **Qué pasa:** al crear un conductor o un estudiante con un RUT ya usado o con el dígito verificador malo, el registro no se guarda, que es lo correcto, pero en pantalla solo aparece "Error al registrar el conductor." o "Error al registrar el estudiante.".
- **Causa:** el servidor sí manda el motivo, pero en el campo `errors` de la respuesta. El formulario muestra primero el campo `message`, que es genérico. Por ejemplo, el servidor responde:
  ```json
  {"message": "Error al registrar el conductor.",
   "errors": {"rut": ["Este RUT ya está registrado en Rutas Seguras como apoderado. Un RUT solo puede usarse para una persona y un rol."]}}
  ```
  La función que arma el mensaje es `extraerError()` de `conductor-form.component.ts`, y el formulario de estudiante sigue el mismo patrón.
- **Impacto:** medio. El administrador no sabe qué corregir y puede pensar que es una falla del sistema.
- **Cómo reproducirlo:**
  1. Entrar como `admin.pumahue@example.com` e ir a Conductores → Nuevo Conductor.
  2. Escribir el RUT `15876231-5`, que es de una apoderada, y completar los demás campos.
  3. Guardar.
- **Evidencia:** `04_conductores_furgones/WEB-CON-03_…`, `WEB-CON-04_…` y `03_estudiantes/WEB-EST-06_…`.
- **Estado:** abierto.

### D-W02 · El mensaje de patente repetida sale en inglés
- **Qué pasa:** al crear un furgón con una patente que ya existe, el error dice "patente: furgon with this patente already exists.".
- **Impacto:** bajo. El registro se rechaza bien, pero el texto es técnico y está en inglés.
- **Cómo reproducirlo:** crear dos furgones con la misma patente.
- **Evidencia:** `04_conductores_furgones/WEB-FUR-02_…`.
- **Estado:** abierto.

## 5.1 Observaciones (no bloquean el uso)

### O-W01 · Contraste del texto gris
- El gris `#6b7c79` de los subtítulos y ayudas queda en 4,17:1 a 4,38:1. WCAG AA pide 4,5:1.
- Basta con oscurecer un poco ese color, por ejemplo a `#5f6f6c`.

### O-W02 · Listas desplegables sin nombre accesible
- Afecta a los `<select>` de Región, Comuna y Plan, y al filtro de la lista de estudiantes. Tienen texto visible encima, pero no está unido al campo con `for`/`id` ni con `aria-label`.
- Un lector de pantalla los anuncia sin nombre.

### O-W03 · El RUT del estudiante se valida solo en el servidor
- El formulario de estudiante deja enviar un RUT con el dígito verificador malo, y el error aparece después de confirmar en "¿Es el apoderado correcto?".
- El formulario de conductor, en cambio, revisa el formato antes de enviar.

### O-W04 · SEO del panel
- Falta la etiqueta `meta description` y un `robots.txt`.
- Para un panel interno con sesión no es necesario. Si se quiere, se puede agregar un `robots.txt` que bloquee a los buscadores.

---

## 6. Cómo repetir las pruebas

1. Levantar el backend (`python manage.py runserver`), los mapas (`node backend/api.js`) y la web (`cd web-admin && npm start`).
2. Restaurar la base de prueba, dentro de `backend`:
   ```powershell
   Copy-Item db_pruebas_original.sqlite3 db.sqlite3 -Force
   ```
3. Correr Playwright y Axe:
   ```powershell
   cd pruebas_uso/web
   npm install
   npx playwright install
   npx playwright test
   npx playwright show-report
   ```
4. Correr Lighthouse, después de hacer `npx ng build` en `web-admin`:
   - en una terminal: `npm run servir-produccion`;
   - en otra: `npm run lighthouse`.
5. Correr las pruebas de componentes: `cd web-admin` y luego `npm test`.

---

## 7. Resumen para quien corrija el código

| ID | Qué arreglar | Dónde |
|---|---|---|
| D-W01 | Mostrar el mensaje del campo `errors` (por ejemplo `errors.rut[0]`) antes que el `message` genérico | `extraerError()` del formulario de conductor y el manejo de errores del formulario de estudiante |
| D-W02 | Mensaje en español para la patente repetida | Validación de unicidad del modelo o serializador de `Furgon` |
| O-W01 | Oscurecer el gris `#6b7c79` | Estilos globales del panel |
| O-W02 | Unir las etiquetas a los `<select>` (`for`/`id` o `aria-label`) | `selector-ubicacion`, formulario de colegio y lista de estudiantes |
