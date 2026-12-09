# TECHNICAL PROFILE — residencia-lupi

## 1. Identificación del proyecto
- **Nombre:** residencia-lupi
- **URL:** https://github.com/mkokol-cc/residencia-lupi
- **Visibilidad:** PUBLIC
- **Tipo:** fullstack-monorepo
- **Estado (evaluado):** activo/reciente
- **Es demo:** No determinable / No evidente
- **Fecha de creación:** 2025-12-17
- **Última actualización (repo):** 2026-03-26
- **Último push:** 2026-03-26
- **Rama por defecto:** main
- **Cantidad de ramas (observadas por API):** 1
- **Commits (muestra):** 10 commits recientes recuperados (límite API); total histórico no determinable sin paginación completa.
- **Último commit (mensaje):** v2 mejorada con  validate token
- **Lenguaje principal:** TypeScript
- **Lenguajes (bytes):** TypeScript (191979 bytes), HTML (95357 bytes), Java (61407 bytes), PLpgSQL (10725 bytes), SCSS (2837 bytes)
- **Tamaño repo:** 78561 KB (metadato GitHub)
- **Completitud de inspección:** alta (cobertura amplia de archivos clave)

## 2. Resumen ejecutivo técnico
residencia-lupi es un proyecto clasificado como fullstack-monorepo en el dominio residencia/hotel/gestión alojamiento, con estado activo/reciente según última actividad (2026-03-26). La evidencia inspeccionada muestra un stack centrado en Angular CLI workspace, Angular ^17.3.0, Spring Boot (Maven), Spring Data JPA, Spring Security y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, Frontend Developer, con potencial de portfolio 8/10 y complejidad técnica estimada 7/10 (confianza 8/10).

## 3. Objetivo y problema que resuelve
- **Descripción declarada:** Sin descripción declarada en GitHub.
- **Objetivo técnico inferido:** Proyecto de tipo fullstack-monorepo en dominio residencia/hotel/gestión alojamiento (objetivo inferido de estructura/código; requiere confirmación de negocio).
- **Problema de negocio/dominio:** residencia/hotel/gestión alojamiento (inferido a partir de nombre, estructura y código; no hay evidencia de requerimientos formales en el repo).
- **Evidencia:** `backend/api/pom.xml, frontend/angular.json, frontend/package.json`.

## 4. Descripción funcional
- **Tipo de aplicación:** fullstack-monorepo.
- **Dominio:** residencia/hotel/gestión alojamiento.
- **Usuarios previstos (inferidos):** 
- Personal administrativo de la residencia
- Administración/gestión
- **Módulos/áreas funcionales detectadas:** 
- Backend - controladores: `AuthController.java`, `ConceptoController.java`, `EntidadController.java`, `GenericController.java`, `MetodoPagoController.java`, `OperacionController.java`, `ProveedorController.java`, `ResidenteController.java`
- Servicios/lógica: `CustomUserDetailsService.java`, `ConceptoService.java`, `EntidadService.java`, `GenericService.java`, `MetodoPagoService.java`, `OperacionService.java`, `ProveedorService.java`, `ResidenteService.java`
- Persistencia/repositorios: `ConceptoRepository.java`, `EntidadRepository.java`, `MetodoPagoRepository.java`, `OperacionRepository.java`, `ProveedorRepository.java`, `ResidenteRepository.java`, `TipoOperacionRepository.java`, `UsuarioRepository.java`
- Frontend - componentes: `app`, `confirm-dialog`, `loader`, `no-data-template`, `sidebar`, `toolbar`, `dialog-concepto`, `dialog-movimiento`, `dialog-operacion`, `dialog-pago`

## 5. Funcionalidades principales
### Implementadas / verificables en código
- Exposición de endpoints REST (evidencia: 12 mapeos detectados)
- Capa de controladores backend (9 archivos)
- Capa/servicios de lógica de negocio (24 archivos detectados)
- Acceso a datos con repositorios Spring Data (8 archivos)
- Interfaz frontend basada en componentes Angular (35 componentes)
- Mecanismos de autenticación/autorización (indicios en código/config)
- Presencia de pruebas automatizadas (25 archivos de test/spec)
- Generación/exportación de PDF (indicio)
- Manejo de archivos/uploads (indicio)

### Parcialmente implementadas / con evidencia incompleta
- Pipeline CI/CD no evidenciado.
- Documentación formal de API (OpenAPI/Swagger) no evidenciada.

### Planificadas / no implementadas / no determinables
- No determinado / no evidenciado en la inspección.

## 6. Arquitectura del software
- **Estilo observado:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security.
- **Patrones/capas detectadas:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security.
- **Separación de responsabilidades:** Presente (capas controller/service/repository/component detectadas).
- **Estructura de directorios (muestra):** `backend/api/.gitattributes, backend/api/.gitignore, backend/api/.mvn/wrapper/maven-wrapper.properties, backend/api/mvnw, backend/api/mvnw.cmd, backend/api/pom.xml, backend/api/src/main/java/com/residencia/api/ApiApplication.java, backend/api/src/main/java/com/residencia/api/config/DataInitializer.java, backend/api/src/main/java/com/residencia/api/config/OpenApiConfig.java, backend/api/src/main/java/com/residencia/api/config/SecurityConfig.java, backend/api/src/main/java/com/residencia/api/controllers/AuthController.java, backend/api/src/main/java/com/residencia/api/controllers/ConceptoController.java...`
- **Indicadores de componentes principales:** controladores=9, servicios=24, repositorios=8, entidades=0, componentes Angular=35.

## 7. Stack tecnológico
- **Lenguajes:** TypeScript (191979 bytes), HTML (95357 bytes), Java (61407 bytes), PLpgSQL (10725 bytes), SCSS (2837 bytes)
- **Frameworks:** Angular CLI workspace, Angular ^17.3.0, Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web, TypeScript
- **Librerías:** Angular Material, JJWT, Lombok, RxJS, Springdoc OpenAPI/Swagger, jsPDF
- **Bases de datos:** H2, PostgreSQL
- **Infraestructura:** No evidenciada
- **Testing:** Pruebas Java (src/test), Pruebas unitarias frontend (*.spec.ts)
- **Integraciones:** No evidenciadas

## 8. Implementación del backend
- **Presencia:** Sí
- **Controladores:** 9 (`AuthController.java, ConceptoController.java, EntidadController.java, GenericController.java, MetodoPagoController.java, OperacionController.java, ProveedorController.java, ResidenteController.java, TipoOperacionController.java`)
- **Servicios:** 9 Java / 15 TS
- **Repositorios:** 8
- **Endpoints detectados (muestra):**
| Método | Ruta | Handler | Archivo |
|---|---|---|---|
| GET | `/api/auth/validate` | `validateToken` | `backend/api/src/main/java/com/residencia/api/controllers/AuthController.java` |
| GET | `/api/conceptos/search` | `search` | `backend/api/src/main/java/com/residencia/api/controllers/ConceptoController.java` |
| GET | `` | `getAll` | `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` |
| GET | `/paged` | `getAllPaged` | `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` |
| GET | `/{id}` | `getOne` | `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` |
| POST | `` | `create` | `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` |
| PUT | `/{id}` | `update` | `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` |
| DELETE | `/{id}` | `delete` | `backend/api/src/main/java/com/residencia/api/controllers/GenericController.java` |
| GET | `/api/operaciones/search` | `search` | `backend/api/src/main/java/com/residencia/api/controllers/OperacionController.java` |
| GET | `/api/proveedores/search` | `search` | `backend/api/src/main/java/com/residencia/api/controllers/ProveedorController.java` |
| GET | `/api/residentes/search` | `search` | `backend/api/src/main/java/com/residencia/api/controllers/ResidenteController.java` |
| GET | `/api/tipos-operacion/search` | `search` | `backend/api/src/main/java/com/residencia/api/controllers/TipoOperacionController.java` |
- **Validaciones / manejo de errores:** No evidenciado claramente en inspección estática.
- **Observación:** Lógica de negocio concentrada en capa service (patrón habitual Spring) — verificar por evidencia de archivos.

## 9. Implementación del frontend
- **Presencia:** Sí
- **Componentes Angular:** 35
- **Rutas detectadas (muestra):** 
- No determinado / no evidenciado en la inspección.
- **Servicios frontend:** 15
- **Gestión de estado:** Indicios de RxJS/servicios; no se evidencia store global (NgRx/Akita) salvo hallazgo explícito
- **Formularios/validaciones:** No evidenciado.
- **Comunicación con API:** HttpClient/servicios HTTP detectados.

## 10. Diseño y persistencia de datos
- Repositorios Spring Data detectados: 8.
- Motores/tecnologías declaradas: H2, PostgreSQL.
- Configuración de datasource en properties/yml (indicio).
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
- Guardas de ruta en frontend (Angular).
- Interceptor HTTP para propagar credenciales/token (indicio).

## 13. Infraestructura y DevOps
- Workflows de GitHub Actions presentes.
- **Variables de entorno / configuración:** application.properties/yml o .env.example detectados (indicio)

## 14. Testing y calidad
- Archivos de prueba detectados: 25.
- Herramienta/indicio: Pruebas Java (src/test).
- Herramienta/indicio: Pruebas unitarias frontend (*.spec.ts).
- **Lint/format (observable):** No evidenciado.
- **Calidad estructural:** separación por capas/componentes observable.

## 15. Competencias técnicas demostradas
| Competencia | Evidencia de implementación | Tecnologías | Evidencia (archivos) | Profundidad |
|---|---|---|---|---|
| Diseño/implementación de API backend | Controladores/handlers REST detectados (9 controladores, 12 mapeos). | Spring Web/REST, Java | `backend/api/src/main/java/com/residencia/api/controllers/AuthController.java; backend/api/src/main/java/com/residencia/api/controllers/ConceptoController.java; backend/api/src/main/java/com/residencia/api/controllers/EntidadController.java` | Intermedia |
| Encapsulación de lógica de negocio | Capa de servicios separada (24 servicios). | Spring Service / servicios TS | `backend/api/src/main/java/com/residencia/api/security/CustomUserDetailsService.java; backend/api/src/main/java/com/residencia/api/services/ConceptoService.java; backend/api/src/main/java/com/residencia/api/services/EntidadService.java` | Intermedia |
| Persistencia y modelado de datos | Entidades JPA: 0; repositorios: 8. | Spring Data JPA, Java | `backend/api/src/main/java/com/residencia/api/repositories/ConceptoRepository.java; backend/api/src/main/java/com/residencia/api/repositories/EntidadRepository.java` | Básica |
| Desarrollo frontend SPA con componentes | 35 componentes Angular detectados; 0 rutas. | Angular, TypeScript, HTML/SCSS | `frontend/src/app/app.component.ts; frontend/src/app/components/confirm-dialog/confirm-dialog.component.ts; frontend/src/app/components/loader/loader.component.ts` | Intermedia |
| Seguridad y control de acceso | Indicios de JWT/guards/interceptores/config de seguridad en código. | Spring Security/JWT/Angular guards | `backend/api/pom.xml; backend/api/pom.xml; backend/api/pom.xml` | Intermedia |
| Testing automatizado (evidencia parcial) | 25 archivos de prueba/spec detectados. | Pruebas Java (src/test), Pruebas unitarias frontend (*.spec.ts) | `backend/api/src/test/java/com/residencia/api/ApiApplicationTests.java; frontend/node_modules/@angular/cdk/schematics/ng-generate/drag-drop/files/__path__/__name@dasherize@if-flat__/__name@dasherize__.component.spec.ts.template; frontend/node_modules/@angular/material/schematics/ng-generate/address-form/files/__path__/__name@dasherize@if-flat__/__name@dasherize__.component.spec.ts.template` | Básica |


## 16. Estado actual del proyecto
- **Estado:** activo/reciente
- **Última actividad:** 2026-03-26
- **Mantenibilidad (observada):** media
- **Documentación existente:** README presente
- **Facilidad de instalación (estimada):** media si hay manifests (pom/package/docker) (no ejecutado).

## 17. Limitaciones y deuda técnica
- No se observó configuración de CI/CD en los archivos inspeccionados.
- Deuda técnica adicional: Sin CI/CD observable; reproducibilidad de despliegue depende de configuración manual.
- Deuda técnica adicional: Dependencias SNAPSHOT o configuración inestable (indicio en pom.xml).

## 18. Evaluación de valor profesional
- Complejidad técnica: **7/10** — basada en cantidad de módulos, stack, endpoints/entidades/componentes e integraciones detectadas.
- Profundidad de implementación: **8/10** — basada en capas presentes, volumen de artefactos y señales de seguridad/testing.
- Calidad técnica observable: **7/10** — basada en estructura, configuración, tests/CI y validaciones visibles (inspección estática).
- Relevancia profesional: **7/10** — alineación con prácticas demandadas (APIs, SPA, persistencia, integraciones).
- Potencial de portfolio: **8/10** — valor demostrativo para procesos de selección.
- Calidad documental observable: **7/10** — README/manifests/docs detectados (no incluye este informe generado).
- **Justificación global:** Evaluación conservadora basada en evidencia estática inspeccionada remotamente; no se ejecutó build ni tests.

## 19. Perfiles laborales relacionados
- Backend Developer
- Java Developer
- Frontend Developer
- Angular Developer
- Full Stack Developer
- QA Automation (básico)

## 20. Conclusiones técnicas
residencia-lupi es un proyecto clasificado como fullstack-monorepo en el dominio residencia/hotel/gestión alojamiento, con estado activo/reciente según última actividad (2026-03-26). La evidencia inspeccionada muestra un stack centrado en Angular CLI workspace, Angular ^17.3.0, Spring Boot (Maven), Spring Data JPA, Spring Security y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, Frontend Developer, con potencial de portfolio 8/10 y complejidad técnica estimada 7/10 (confianza 8/10).
- **Recomendación para portfolio:** Priorizar en portfolio técnico por evidencia de implementación completa relativa.
