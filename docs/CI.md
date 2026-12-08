# CI verificada — V1

Ejecución [43425880532](https://github.com/AlexC-0/entrega-fiable-eventos-pedidos/actions/runs/43425880532), intento 1, push a main:
completed / success sobre [5dc65b41ba612493a3a96252f7718ad2a7d5bf3b](https://github.com/AlexC-0/entrega-fiable-eventos-pedidos/commit/5dc65b41ba612493a3a96252f7718ad2a7d5bf3b).
El cierre documental contrastó los metadatos públicos del run, el job verificar
(131887043716), sus pasos y los resúmenes de logs. La consulta de estos registros
no ejecutó ni repitió CI.

| Suite | Resultado remoto leído |
| --- | --- |
| test:core | 20/20 |
| test:http | 22/22 |
| test:delivery | 21/21 |
| test:operations | 11/11 |

74 casos, cero fallos, cancelados u omitidos. Instalación reproducible, preparación
del contenedor, tipos y compilación también concluyeron success.
Los 74 resultados locales anteriores se documentan por separado en [STATUS](STATUS.md).
La evidencia pertenece a ese SHA. Los commits posteriores requieren sus propias
comprobaciones y no se consideran cubiertos por este run.

## Comprobación de la revisión documental

El 8 de diciembre de 2026 se consultó la CI propia de
[218feb1](https://github.com/AlexC-0/entrega-fiable-eventos-pedidos/commit/218feb1ae0daef6f6dcf3e4e3a5ed0f7525e07c2):
[44539055905](https://github.com/AlexC-0/entrega-fiable-eventos-pedidos/actions/runs/44539055905),
completed / success. El job verificar 135612204843 y sus logs confirman instalación,
tipos, compilación y 20/22/21/11 casos correctos, sin fallos, cancelados u omitidos.
Esta evidencia pertenece a 218feb1 y no cubre modificaciones locales posteriores.
La consulta no ejecutó CI ni suites locales. El cierre técnico original mantiene
su referencia a 5dc65b4 y al run 43425880532.

## Configuración publicada

[Workflow](../.github/workflows/ci.yml) para push a main y pull_request.
Ubuntu 24.04, Node 24.13.0 y npm 11.21.2 explícito mediante npx, igual que local.
permissions: contents: read; timeout 15 minutos; sin despliegue ni escritura remota.

## Servicio y permisos

Servicio postgres:18.7-bookworm, versión concreta listada en el
[catálogo oficial de imágenes](https://github.com/docker-library/official-images/blob/master/library/postgres).
Healthcheck pg_isready antes de los pasos y puerto dinámico del servicio.
Se usa el cliente psql del runner, no su servidor PostgreSQL local.

[scripts/ci-database.sql](../scripts/ci-database.sql) es exclusivamente para el
contenedor efímero. El superusuario crea la base entrega_fiable_eventos_pedidos_test,
p03_prueba y p03_api_prueba, revoca acceso público y concede:

- p03_prueba: CONNECT y CREATE en esa base, para sus esquemas efímeros.
- p03_api_prueba: CONNECT; el fixture propietario concede el mismo conjunto
  limitado de tablas que usa la API y elimina solo su esquema al terminar.

Ambos roles son ordinarios, sin CREATEDB/CREATEROLE. Las suites no usan superusuario.
Las contraseñas visibles de CI son exclusivas del contenedor desechable, no secretos
personales ni valores de .env. La variable administrativa existe solo en preparación.
No ejecutar este SQL sobre desarrollo.

No se necesitan .env, .local, PostgreSQL portátil Windows ni credenciales de desarrollo.
La ausencia de TEST_DATABASE_URL, TEST_API_DATABASE_URL o PostgreSQL provoca fallo.
Las suites verifican current_database antes de escribir o limpiar.

## Pasos y validación estática histórica

npm ci y git diff --exit-code -- package-lock.json; typecheck; build; test:core,
test:http, test:delivery y test:operations, secuencialmente. Sin skip,
continue-on-error ni reintentos generales. El experimento histórico pg-boss no se ejecuta.

Acciones oficiales fijadas a los SHA obtenidos de sus referencias v7:

| Acción | SHA verificado |
| --- | --- |
| actions/checkout | 3d3c42e5aac5ba805825da76410c181273ba90b1 |
| actions/setup-node | 949feb2413d6458794dcd2491c4babbbce0c15c1 |

checkout no conserva credenciales y setup-node desactiva caché automática.
Se consultaron los manifiestos oficiales de
[checkout](https://github.com/actions/checkout/blob/3d3c42e5aac5ba805825da76410c181273ba90b1/action.yml)
y [setup-node](https://github.com/actions/setup-node/blob/949feb2413d6458794dcd2491c4babbbce0c15c1/action.yml),
la [guía de servicios PostgreSQL](https://docs.github.com/en/actions/tutorials/use-containerized-services/create-postgresql-service-containers)
y el [inventario Ubuntu 24.04](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md).

Revisión estática local con actionlint 1.7.12, binario privado en .local descargado
de su [publicación oficial](https://github.com/rhysd/actionlint/releases/tag/v1.7.12)
y SHA-256 del archivo verificado:
6e7241b51e6817ea6a047693d8e6fed13b31819c9a0dd6c5a726e1592d22f6e9.
Sin instalación global. No hay shellcheck/pyflakes locales; se desactivaron esas
integraciones y se revisaron manualmente los comandos y SQL. actionlint final: código 0.
La primera revisión detectó índices numéricos en ports; se corrigieron a claves de texto.

Tras su validación estática, la CI estaba preparada y revisada, todavía sin ejecución remota.
Esa situación histórica quedó resuelta con el run enlazado al inicio.
No se instaló ni reparó Docker/WSL ni se ejecutó el SQL de CI contra desarrollo.
Durante el cierre documental solo se revisaron documentos y evidencias existentes; la configuración
publicada permanece intacta.
