# EVIDENCE — docker-deploy

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `angular/angular.json` — Archivo relevante de implementación/configuración.
- `angular/package.json` — Manifiesto Node/Angular: dependencias y scripts.
- `angular/tsconfig.json` — Archivo relevante de implementación/configuración.
- `bin/pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `docker-compose.yml` — Infraestructura de despliegue.
- `pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `angular/README.md` — Archivo relevante de implementación/configuración.
- `src/main/java/com/articulo/controllers/ArticuloController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/articulo/controllers/ComboController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/articulo/controllers/GrupoArticuloController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/articulo/repositoies/ArticuloComboRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/articulo/repositoies/ArticuloRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/articulo/repositoies/BaseItemRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/articulo/repositoies/ComboRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/articulo/repositoies/GrupoArticuloRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/articulo/services/ArticuloComboService.java` — Servicio: lógica de negocio.
- `src/main/java/com/articulo/services/ArticuloService.java` — Servicio: lógica de negocio.
- `src/main/java/com/articulo/services/BaseItemService.java` — Servicio: lógica de negocio.
- `src/main/java/com/articulo/services/ComboService.java` — Servicio: lógica de negocio.
- `src/main/java/com/articulo/services/GrupoArticuloService.java` — Servicio: lógica de negocio.
- `src/main/java/com/usuario/controllers/LoginController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/usuario/controllers/PerfilController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/usuario/controllers/RolController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/usuario/controllers/UsuarioController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/usuario/services/PerfilService.java` — Servicio: lógica de negocio.

## Endpoints REST detectados (muestra)
- `GET /{negocio}/articulo` -> `listar` (src/main/java/com/articulo/controllers/ArticuloController.java)
- `GET /{negocio}/articulo/count` -> `contar` (src/main/java/com/articulo/controllers/ArticuloController.java)
- `POST /{negocio}/articulo` -> `nuevo` (src/main/java/com/articulo/controllers/ArticuloController.java)
- `POST /{negocio}/articulo/{id}` -> `editar` (src/main/java/com/articulo/controllers/ArticuloController.java)
- `DELETE /{negocio}/articulo/{id}` -> `borrar` (src/main/java/com/articulo/controllers/ArticuloController.java)
- `GET /{negocio}/combo` -> `listar` (src/main/java/com/articulo/controllers/ComboController.java)
- `GET /{negocio}/combo/count` -> `contar` (src/main/java/com/articulo/controllers/ComboController.java)
- `POST /{negocio}/combo` -> `nuevo` (src/main/java/com/articulo/controllers/ComboController.java)
- `POST /{negocio}/combo/{id}` -> `editar` (src/main/java/com/articulo/controllers/ComboController.java)
- `DELETE /{negocio}/combo/{id}` -> `borrar` (src/main/java/com/articulo/controllers/ComboController.java)
- `GET /{negocio}/grupo-articulo` -> `listar` (src/main/java/com/articulo/controllers/GrupoArticuloController.java)
- `POST /{negocio}/grupo-articulo` -> `nuevo` (src/main/java/com/articulo/controllers/GrupoArticuloController.java)
- `POST /{negocio}/grupo-articulo/{id}` -> `editar` (src/main/java/com/articulo/controllers/GrupoArticuloController.java)
- `DELETE /{negocio}/grupo-articulo/{id}` -> `borrar` (src/main/java/com/articulo/controllers/GrupoArticuloController.java)
- `GET /my-account` -> `getAuthenticatedUser` (src/main/java/com/usuario/controllers/LoginController.java)
- `POST /signup` -> `signup` (src/main/java/com/usuario/controllers/LoginController.java)
- `POST /login` -> `login` (src/main/java/com/usuario/controllers/LoginController.java)
- `POST /my-account` -> `editAuthenticatedUser` (src/main/java/com/usuario/controllers/LoginController.java)
- `GET /perfil` -> `listarPerfiles` (src/main/java/com/usuario/controllers/PerfilController.java)
- `POST /perfil` -> `guardarPerfil` (src/main/java/com/usuario/controllers/PerfilController.java)
- `DELETE /perfil/{id}` -> `eliminarPerfil` (src/main/java/com/usuario/controllers/PerfilController.java)
- `GET /rol` -> `listarRoles` (src/main/java/com/usuario/controllers/RolController.java)
- `GET /usuario` -> `listarUsuarios` (src/main/java/com/usuario/controllers/UsuarioController.java)
- `POST /usuario` -> `guardarUsuario` (src/main/java/com/usuario/controllers/UsuarioController.java)
- `DELETE /usuario/{id}` -> `eliminarUsuario` (src/main/java/com/usuario/controllers/UsuarioController.java)
- `GET /{negocio}/cliente` -> `listar` (src/main/java/com/venta/controllers/ClienteController.java)
- `POST /{negocio}/cliente/{id}` -> `editar` (src/main/java/com/venta/controllers/ClienteController.java)
- `GET /{negocio}/venta` -> `listar` (src/main/java/com/venta/controllers/VentaController.java)
- `GET /{negocio}/venta/count` -> `contar` (src/main/java/com/venta/controllers/VentaController.java)
- `POST /{negocio}/venta` -> `nuevo` (src/main/java/com/venta/controllers/VentaController.java)
- `DELETE /{negocio}/venta/{id}` -> `borrar` (src/main/java/com/venta/controllers/VentaController.java)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `pom.xml:72` — `<artifactId>jjwt-api</artifactId>`
  - `pom.xml:77` — `<artifactId>jjwt-impl</artifactId>`
  - `pom.xml:83` — `<artifactId>jjwt-jackson</artifactId>`
  - `src/main/java/com/usuario/controllers/LoginController.java:22` — `import com.usuario.jwt.JwtHelper;`
  - `src/main/java/com/usuario/controllers/LoginController.java:54` — `String token = JwtHelper.generateToken(usuario.getNombre());`
- **Persistencia/DB:**
  - `bin/pom.xml:50` — `<groupId>org.hibernate</groupId>`
  - `bin/pom.xml:51` — `<artifactId>hibernate-core</artifactId>`
  - `bin/pom.xml:55` — `<groupId>org.hibernate</groupId>`
  - `bin/pom.xml:56` — `<artifactId>hibernate-entitymanager</artifactId>`
  - `src/main/java/com/articulo/repositoies/ArticuloComboRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
- **Testing:**
  - `angular/src/app/usuario/model/authority.spec.ts:3` — `describe('Authority', () => {`
  - `angular/src/app/usuario/model/authority.spec.ts:4` — `it('should create an instance', () => {`
  - `angular/src/app/articulo/services/articulo.service.ts:74` — `async edit(id:number, articulo:Articulo): Promise<Articulo>{`
  - `angular/src/app/articulo/services/combo.service.ts:74` — `async edit(id:number, combo:Combo): Promise<Combo>{`
  - `angular/src/app/articulo/services/grupo-articulo.service.ts:43` — `async edit(id:number, grupoArticulo:GrupoArticulo): Promise<GrupoArticulo>{`
- **CI/CD:**
  - `docker-compose.yml:6` — `container_name: angular_app`
  - `docker-compose.yml:14` — `container_name: java_app`
  - `docker-compose.yml:26` — `container_name: java_db`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
