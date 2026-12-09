# EVIDENCE — residencia-lupi

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `backend/api/pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `frontend/angular.json` — Archivo relevante de implementación/configuración.
- `frontend/package.json` — Manifiesto Node/Angular: dependencias y scripts.
- `frontend/tsconfig.json` — Archivo relevante de implementación/configuración.
- `frontend/README.md` — Archivo relevante de implementación/configuración.
- `backend/api/src/main/java/com/residencia/api/controllers/AuthController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/security/CustomUserDetailsService.java` — Servicio: lógica de negocio, Seguridad/autenticación.
- `demo/readme.md` — Archivo relevante de implementación/configuración.
- `backend/api/src/main/java/com/residencia/api/controllers/ConceptoController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/EntidadController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/MetodoPagoController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/OperacionController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/ProveedorController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/ResidenteController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/controllers/TipoOperacionController.java` — Controlador: endpoints/capa de entrada.
- `backend/api/src/main/java/com/residencia/api/repositories/ConceptoRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/EntidadRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/MetodoPagoRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/OperacionRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/ProveedorRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/ResidenteRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/TipoOperacionRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/repositories/UsuarioRepository.java` — Repositorio: acceso a datos.
- `backend/api/src/main/java/com/residencia/api/services/ConceptoService.java` — Servicio: lógica de negocio.

## Endpoints REST detectados (muestra)
- `GET /api/auth/validate` -> `validateToken` (backend/api/src/main/java/com/residencia/api/controllers/AuthController.java)
- `GET /api/conceptos/search` -> `search` (backend/api/src/main/java/com/residencia/api/controllers/ConceptoController.java)
- `GET ` -> `getAll` (backend/api/src/main/java/com/residencia/api/controllers/GenericController.java)
- `GET /paged` -> `getAllPaged` (backend/api/src/main/java/com/residencia/api/controllers/GenericController.java)
- `GET /{id}` -> `getOne` (backend/api/src/main/java/com/residencia/api/controllers/GenericController.java)
- `POST ` -> `create` (backend/api/src/main/java/com/residencia/api/controllers/GenericController.java)
- `PUT /{id}` -> `update` (backend/api/src/main/java/com/residencia/api/controllers/GenericController.java)
- `DELETE /{id}` -> `delete` (backend/api/src/main/java/com/residencia/api/controllers/GenericController.java)
- `GET /api/operaciones/search` -> `search` (backend/api/src/main/java/com/residencia/api/controllers/OperacionController.java)
- `GET /api/proveedores/search` -> `search` (backend/api/src/main/java/com/residencia/api/controllers/ProveedorController.java)
- `GET /api/residentes/search` -> `search` (backend/api/src/main/java/com/residencia/api/controllers/ResidenteController.java)
- `GET /api/tipos-operacion/search` -> `search` (backend/api/src/main/java/com/residencia/api/controllers/TipoOperacionController.java)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `backend/api/pom.xml:91` — `<!-- JWT -->`
  - `backend/api/pom.xml:94` — `<artifactId>jjwt-api</artifactId>`
  - `backend/api/pom.xml:99` — `<artifactId>jjwt-impl</artifactId>`
  - `backend/api/pom.xml:105` — `<artifactId>jjwt-jackson</artifactId>`
  - `backend/api/src/main/java/com/residencia/api/controllers/AuthController.java:3` — `import com.residencia.api.dtos.JwtResponse;`
- **Persistencia/DB:**
  - `backend/api/src/main/java/com/residencia/api/repositories/ConceptoRepository.java:4` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `backend/api/src/main/java/com/residencia/api/repositories/ConceptoRepository.java:11` — `public interface ConceptoRepository extends JpaRepository<Concepto, Long>, JpaSpecificationExecutor<Concepto> {`
  - `backend/api/src/main/java/com/residencia/api/repositories/EntidadRepository.java:4` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `backend/api/src/main/java/com/residencia/api/repositories/EntidadRepository.java:11` — `public interface EntidadRepository extends JpaRepository<Entidad, Long>, JpaSpecificationExecutor<Entidad> {`
  - `backend/api/src/main/java/com/residencia/api/repositories/MetodoPagoRepository.java:4` — `import org.springframework.data.jpa.repository.JpaRepository;`
- **Testing:**
  - `backend/api/src/main/java/com/residencia/api/controllers/AuthController.java:72` — `signUpRequest.getUsername() + "@test.com",`
  - `backend/api/src/main/java/com/residencia/api/repositories/EntidadRepository.java:13` — `Optional<Entidad> findByDniCuit(String dniCuit);`
  - `backend/api/src/main/java/com/residencia/api/repositories/ProveedorRepository.java:12` — `Optional<Proveedor> findByDniCuit(String dniCuit);`
  - `backend/api/src/main/java/com/residencia/api/repositories/ResidenteRepository.java:15` — `Optional<Residente> findByDniCuit(String dniCuit);`
  - `frontend/src/app/custom-services/auth.service.ts:52` — `const payload = JSON.parse(atob(token.split('.')[1]));`
- **CI/CD:**
  - `frontend/src/app/services/sesion.service.ts:66` — `setUsername(username:string){`
  - `frontend/src/app/services/session.service.ts:60` — `setUsername(username:string){`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
