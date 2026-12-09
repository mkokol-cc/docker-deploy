# TECHNICAL PROFILE — docker-deploy

## 1. Identificación del proyecto
- **Nombre:** docker-deploy
- **URL:** https://github.com/mkokol-cc/docker-deploy
- **Visibilidad:** PUBLIC
- **Tipo:** infra-deploy
- **Estado (evaluado):** inactivo
- **Es demo:** No determinable / No evidente
- **Fecha de creación:** 2024-06-19
- **Última actualización (repo):** 2024-06-19
- **Último push:** 2024-06-19
- **Rama por defecto:** main
- **Cantidad de ramas (observadas por API):** 1
- **Commits (muestra):** 1 commits recientes recuperados (límite API); total histórico no determinable sin paginación completa.
- **Último commit (mensaje):** first commit
- **Lenguaje principal:** CSS
- **Lenguajes (bytes):** CSS (214909 bytes), TypeScript (156544 bytes), Java (120949 bytes), HTML (108024 bytes), SCSS (25514 bytes)
- **Tamaño repo:** 130271 KB (metadato GitHub)
- **Completitud de inspección:** alta (cobertura amplia de archivos clave)

## 2. Resumen ejecutivo técnico
docker-deploy es un proyecto clasificado como infra-deploy en el dominio infraestructura/deploy, con estado inactivo según última actividad (2024-06-19). La evidencia inspeccionada muestra un stack centrado en Angular CLI workspace, Angular ^17.3.0, Spring Boot (Maven), Spring Data JPA, Spring Security y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, Frontend Developer, con potencial de portfolio 7/10 y complejidad técnica estimada 6/10 (confianza 8/10).

## 3. Objetivo y problema que resuelve
- **Descripción declarada:** Sin descripción declarada en GitHub.
- **Objetivo técnico inferido:** Proyecto de tipo infra-deploy en dominio infraestructura/deploy (objetivo inferido de estructura/código; requiere confirmación de negocio).
- **Problema de negocio/dominio:** infraestructura/deploy (inferido a partir de nombre, estructura y código; no hay evidencia de requerimientos formales en el repo).
- **Evidencia:** `angular/angular.json, angular/package.json, angular/tsconfig.json`.

## 4. Descripción funcional
- **Tipo de aplicación:** infra-deploy.
- **Dominio:** infraestructura/deploy.
- **Usuarios previstos (inferidos):** 
- No determinable con evidencia estática suficiente.
- **Módulos/áreas funcionales detectadas:** 
- Backend - controladores: `ArticuloController.java`, `ComboController.java`, `GrupoArticuloController.java`, `LoginController.java`, `PerfilController.java`, `RolController.java`, `UsuarioController.java`, `ClienteController.java`
- Servicios/lógica: `articulo.service.ts`, `combo.service.ts`, `grupo-articulo.service.ts`, `sweetalert.service.ts`, `login.service.ts`, `perfil.service.ts`, `rol.service.ts`, `usuario.service.ts`
- Persistencia/repositorios: `ArticuloComboRepository.java`, `ArticuloRepository.java`, `BaseItemRepository.java`, `ComboRepository.java`, `GrupoArticuloRepository.java`, `ClienteRepository.java`, `DetalleVentaRepository.java`, `VentaRepository.java`
- Frontend - componentes: `app`, `articulo-form-new`, `articulo-table`, `barcode`, `combo-form-new`, `combo-table`, `grupo-articulo-form-new`, `grupo-articulo-table`, `image-input-form`, `dashboard`

## 5. Funcionalidades principales
### Implementadas / verificables en código
- Exposición de endpoints REST (evidencia: 31 mapeos detectados)
- Capa de controladores backend (10 archivos)
- Capa/servicios de lógica de negocio (21 archivos detectados)
- Acceso a datos con repositorios Spring Data (8 archivos)
- Interfaz frontend basada en componentes Angular (31 componentes)
- Mecanismos de autenticación/autorización (indicios en código/config)
- Presencia de pruebas automatizadas (59 archivos de test/spec)
- Generación/exportación de PDF (indicio)
- Manejo de archivos/uploads (indicio)

### Parcialmente implementadas / con evidencia incompleta
- Documentación formal de API (OpenAPI/Swagger) no evidenciada.

### Planificadas / no implementadas / no determinables
- No determinado / no evidenciado en la inspección.

## 6. Arquitectura del software
- **Estilo observado:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Despliegue multi-servicio con Docker Compose.
- **Patrones/capas detectadas:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Despliegue multi-servicio con Docker Compose.
- **Separación de responsabilidades:** Presente (capas controller/service/repository/component detectadas).
- **Estructura de directorios (muestra):** `.classpath, .mvn/wrapper/maven-wrapper.jar, .mvn/wrapper/maven-wrapper.properties, .project, .settings/.jsdtscope, .settings/org.eclipse.core.resources.prefs, .settings/org.eclipse.jdt.apt.core.prefs, .settings/org.eclipse.jdt.core.prefs, .settings/org.eclipse.wst.common.component, .settings/org.eclipse.wst.common.project.facet.core.xml, .settings/org.eclipse.wst.jsdt.ui.superType.container, .settings/org.eclipse.wst.jsdt.ui.superType.name...`
- **Indicadores de componentes principales:** controladores=10, servicios=21, repositorios=8, entidades=0, componentes Angular=31.

## 7. Stack tecnológico
- **Lenguajes:** CSS (214909 bytes), TypeScript (156544 bytes), Java (120949 bytes), HTML (108024 bytes), SCSS (25514 bytes)
- **Frameworks:** Angular CLI workspace, Angular ^17.3.0, Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web, TypeScript
- **Librerías:** Angular Material, Bean Validation (Jakarta Validation), JJWT, RxJS, SweetAlert2, jsPDF
- **Bases de datos:** H2, PostgreSQL
- **Infraestructura:** Docker Compose
- **Testing:** Pruebas Java (src/test), Pruebas unitarias frontend (*.spec.ts)
- **Integraciones:** No evidenciadas

## 8. Implementación del backend
- **Presencia:** Sí
- **Controladores:** 10 (`ArticuloController.java, ComboController.java, GrupoArticuloController.java, LoginController.java, PerfilController.java, RolController.java, UsuarioController.java, ClienteController.java, DetalleVentaController.java, VentaController.java`)
- **Servicios:** 11 Java / 10 TS
- **Repositorios:** 8
- **Endpoints detectados (muestra):**
| Método | Ruta | Handler | Archivo |
|---|---|---|---|
| GET | `/{negocio}/articulo` | `listar` | `src/main/java/com/articulo/controllers/ArticuloController.java` |
| GET | `/{negocio}/articulo/count` | `contar` | `src/main/java/com/articulo/controllers/ArticuloController.java` |
| POST | `/{negocio}/articulo` | `nuevo` | `src/main/java/com/articulo/controllers/ArticuloController.java` |
| POST | `/{negocio}/articulo/{id}` | `editar` | `src/main/java/com/articulo/controllers/ArticuloController.java` |
| DELETE | `/{negocio}/articulo/{id}` | `borrar` | `src/main/java/com/articulo/controllers/ArticuloController.java` |
| GET | `/{negocio}/combo` | `listar` | `src/main/java/com/articulo/controllers/ComboController.java` |
| GET | `/{negocio}/combo/count` | `contar` | `src/main/java/com/articulo/controllers/ComboController.java` |
| POST | `/{negocio}/combo` | `nuevo` | `src/main/java/com/articulo/controllers/ComboController.java` |
| POST | `/{negocio}/combo/{id}` | `editar` | `src/main/java/com/articulo/controllers/ComboController.java` |
| DELETE | `/{negocio}/combo/{id}` | `borrar` | `src/main/java/com/articulo/controllers/ComboController.java` |
| GET | `/{negocio}/grupo-articulo` | `listar` | `src/main/java/com/articulo/controllers/GrupoArticuloController.java` |
| POST | `/{negocio}/grupo-articulo` | `nuevo` | `src/main/java/com/articulo/controllers/GrupoArticuloController.java` |
| POST | `/{negocio}/grupo-articulo/{id}` | `editar` | `src/main/java/com/articulo/controllers/GrupoArticuloController.java` |
| DELETE | `/{negocio}/grupo-articulo/{id}` | `borrar` | `src/main/java/com/articulo/controllers/GrupoArticuloController.java` |
| GET | `/my-account` | `getAuthenticatedUser` | `src/main/java/com/usuario/controllers/LoginController.java` |
| POST | `/signup` | `signup` | `src/main/java/com/usuario/controllers/LoginController.java` |
| POST | `/login` | `login` | `src/main/java/com/usuario/controllers/LoginController.java` |
| POST | `/my-account` | `editAuthenticatedUser` | `src/main/java/com/usuario/controllers/LoginController.java` |
| GET | `/perfil` | `listarPerfiles` | `src/main/java/com/usuario/controllers/PerfilController.java` |
| POST | `/perfil` | `guardarPerfil` | `src/main/java/com/usuario/controllers/PerfilController.java` |
| DELETE | `/perfil/{id}` | `eliminarPerfil` | `src/main/java/com/usuario/controllers/PerfilController.java` |
| GET | `/rol` | `listarRoles` | `src/main/java/com/usuario/controllers/RolController.java` |
| GET | `/usuario` | `listarUsuarios` | `src/main/java/com/usuario/controllers/UsuarioController.java` |
| POST | `/usuario` | `guardarUsuario` | `src/main/java/com/usuario/controllers/UsuarioController.java` |
| DELETE | `/usuario/{id}` | `eliminarUsuario` | `src/main/java/com/usuario/controllers/UsuarioController.java` |
- **Validaciones / manejo de errores:** Indicios de validación (@Valid/Validator/constraints) detectados.
- **Observación:** Lógica de negocio concentrada en capa service (patrón habitual Spring) — verificar por evidencia de archivos.

## 9. Implementación del frontend
- **Presencia:** Sí
- **Componentes Angular:** 31
- **Rutas detectadas (muestra):** 
- No determinado / no evidenciado en la inspección.
- **Servicios frontend:** 10
- **Gestión de estado:** Indicios de RxJS/servicios; no se evidencia store global (NgRx/Akita) salvo hallazgo explícito
- **Formularios/validaciones:** No evidenciado.
- **Comunicación con API:** HttpClient/servicios HTTP detectados.

## 10. Diseño y persistencia de datos
- Repositorios Spring Data detectados: 8.
- Motores/tecnologías declaradas: H2, PostgreSQL.
- **Entidades (muestra):**
- No determinado / no evidenciado en la inspección.

## 11. APIs e integraciones
- **APIs expuestas:** Sí, REST (según endpoints detectados)
- **Integraciones externas:** No evidenciadas
- **Comunicación interna:** Frontend Angular consume backend vía HTTP (indicio)

## 12. Seguridad
- Configuración Spring Security detectada.
- Manejo de JWT/filtro de autenticación detectado en código.
- Uso de PasswordEncoder/BCrypt para hash de contraseñas (indicio).
- Reglas de autorización por roles/authorities (indicio).
- Guardas de ruta en frontend (Angular).
- Interceptor HTTP para propagar credenciales/token (indicio).

## 13. Infraestructura y DevOps
- Dockerfile presente.
- Docker Compose presente.
- **Variables de entorno / configuración:** application.properties/yml o .env.example detectados (indicio)

## 14. Testing y calidad
- Archivos de prueba detectados: 59.
- Herramienta/indicio: Pruebas Java (src/test).
- Herramienta/indicio: Pruebas unitarias frontend (*.spec.ts).
- **Lint/format (observable):** No evidenciado.
- **Calidad estructural:** separación por capas/componentes observable.

## 15. Competencias técnicas demostradas
| Competencia | Evidencia de implementación | Tecnologías | Evidencia (archivos) | Profundidad |
|---|---|---|---|---|
| Diseño/implementación de API backend | Controladores/handlers REST detectados (10 controladores, 31 mapeos). | Spring Web/REST, Java | `src/main/java/com/articulo/controllers/ArticuloController.java; src/main/java/com/articulo/controllers/ComboController.java; src/main/java/com/articulo/controllers/GrupoArticuloController.java` | Intermedia |
| Encapsulación de lógica de negocio | Capa de servicios separada (21 servicios). | Spring Service / servicios TS | `angular/src/app/articulo/services/articulo.service.ts; angular/src/app/articulo/services/combo.service.ts; angular/src/app/articulo/services/grupo-articulo.service.ts` | Intermedia |
| Persistencia y modelado de datos | Entidades JPA: 0; repositorios: 8. | Spring Data JPA, Java | `src/main/java/com/articulo/repositoies/ArticuloComboRepository.java; src/main/java/com/articulo/repositoies/ArticuloRepository.java` | Básica |
| Desarrollo frontend SPA con componentes | 31 componentes Angular detectados; 0 rutas. | Angular, TypeScript, HTML/SCSS | `angular/src/app/app.component.ts; angular/src/app/articulo/components/articulo-form-new/articulo-form-new.component.ts; angular/src/app/articulo/components/articulo-table/articulo-table.component.ts` | Intermedia |
| Seguridad y control de acceso | Indicios de JWT/guards/interceptores/config de seguridad en código. | Spring Security/JWT/Angular guards | `bin/pom.xml; bin/pom.xml; bin/pom.xml` | Intermedia |
| Testing automatizado (evidencia parcial) | 59 archivos de prueba/spec detectados. | Pruebas Java (src/test), Pruebas unitarias frontend (*.spec.ts) | `angular/src/app/app.component.spec.ts; angular/src/app/articulo/components/articulo-form-new/articulo-form-new.component.spec.ts; angular/src/app/articulo/components/articulo-table/articulo-table.component.spec.ts` | Básica |
| Contenerización / configuración de despliegue | Artefactos: Docker Compose. | Docker Compose | `angular/dockerfile; angular/src/assets/themplate/vendor/fontawesome-free/svgs/brands/docker.svg; docker-compose.yml; dockerfile` | Básica |


## 16. Estado actual del proyecto
- **Estado:** inactivo
- **Última actividad:** 2024-06-19
- **Mantenibilidad (observada):** media
- **Documentación existente:** README presente
- **Facilidad de instalación (estimada):** media si hay manifests (pom/package/docker) (no ejecutado).

## 17. Limitaciones y deuda técnica
- Análisis basado en inspección remota por API de archivos clave (sin clonado ni ejecución); pueden existir módulos no cubiertos.
- Deuda técnica adicional: Dependencias SNAPSHOT o configuración inestable (indicio en pom.xml).

## 18. Evaluación de valor profesional
- Complejidad técnica: **6/10** — basada en cantidad de módulos, stack, endpoints/entidades/componentes e integraciones detectadas.
- Profundidad de implementación: **8/10** — basada en capas presentes, volumen de artefactos y señales de seguridad/testing.
- Calidad técnica observable: **7/10** — basada en estructura, configuración, tests/CI y validaciones visibles (inspección estática).
- Relevancia profesional: **5/10** — alineación con prácticas demandadas (APIs, SPA, persistencia, integraciones).
- Potencial de portfolio: **7/10** — valor demostrativo para procesos de selección.
- Calidad documental observable: **6/10** — README/manifests/docs detectados (no incluye este informe generado).
- **Justificación global:** Evaluación conservadora basada en evidencia estática inspeccionada remotamente; no se ejecutó build ni tests.

## 19. Perfiles laborales relacionados
- Backend Developer
- Java Developer
- Frontend Developer
- Angular Developer
- Full Stack Developer
- DevOps/Deployment (básico)
- QA Automation (básico)

## 20. Conclusiones técnicas
docker-deploy es un proyecto clasificado como infra-deploy en el dominio infraestructura/deploy, con estado inactivo según última actividad (2024-06-19). La evidencia inspeccionada muestra un stack centrado en Angular CLI workspace, Angular ^17.3.0, Spring Boot (Maven), Spring Data JPA, Spring Security y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, Frontend Developer, con potencial de portfolio 7/10 y complejidad técnica estimada 6/10 (confianza 8/10).
- **Recomendación para portfolio:** Priorizar en portfolio técnico por evidencia de implementación completa relativa.
