---
inclusion: always
---
# Perfil tributario de la agencia

Los agentes `sdlc-*-col` leen este archivo antes de cualquier tarea. Los datos de la agencia viven aquí y no en la central del pack `jurisdiction-co`.

## Identidad

- Razón social: BORONDOTOURS S.A.S.
- NIT: 902.080.308
- Seccional de impuestos: Cali (Impuestos de Cali).
- Domicilio: Cali, Valle del Cauca.
- Inscripción en el RUT: 2026-06-30.
- Inicio de actividad: 2026-06-18.
- Actúa como intermediaria: vende servicios de terceros y su ingreso propio es la comisión o el margen. Por tipo de servicio lo decide `legal-col` con `contador-col`.
- Constitución: documento privado del 2026-06-18, inscrito en la Cámara de Comercio de Cali el 2026-06-22. Matrícula 1290348-16. Establecimiento BORONDOTOURS, matrícula 1291303-2.
- Tamaño: microempresa. Grupo NIIF III. Pequeña empresa joven según la Ley 1780 de 2016.
- Capital suscrito y pagado: $200.000.
- Inscrita en el RIT de Cali (ICA).
- Representante legal: el gerente. Tiene un suplente.

## Registro Nacional de Turismo (RNT)

| RNT | Categoría | Asignado | Vence |
|---|---|---|---|
| 294364 | Agencia de viajes y de turismo | 2026-07-05 | 2027-03-31 |
| 294365 | Agencia de viajes operadora | 2026-07-05 | 2027-03-31 |

- Los soportes están en la carpeta de Drive `1PBufiEgvAWRIRTHvzMITkx4tCJC0yV5A`: RUT, certificado de Cámara de Comercio y los dos RNT.
- Es aportante de la contribución parafiscal al turismo (Fontur) desde julio de 2026.
- Renueva el RNT entre el 1 de enero y el 31 de marzo de cada año.

## Actividad económica (CIIU)

- 7911 principal (agencias de viajes).
- 7912 secundaria (operadores turísticos).
- 7990 otra (otros servicios de reserva y actividades relacionadas).

## Responsabilidades del RUT (casilla 53)

| Código | Estado |
|---|---|
| 05 Renta ordinario | Vigente en el RUT |
| 07 Retención en la fuente | Vigente en el RUT |
| 14 Informante de exógena | Vigente en el RUT |
| 33 INC | Retirado por la DIAN de oficio. Ya no aparece en el RUT del 2026-12-15 (documento 141296484321). |
| 55 Informante de beneficiarios finales | No aparece. Pendiente de agregar para presentar el RUB. |
| 42 Obligado a llevar contabilidad | Vigente en el RUT |
| 48 IVA | Vigente en el RUT. En 2026 el IVA es bimestral por ser el primer año de operación (Oficio DIAN 6416 de 2017). |
| 52 Facturador electrónico | Vigente en el RUT desde la actualización de oficio del 2026-12-15 (habilitación hecha en Alegra). |

## Contabilidad y facturación (estado al 2026-12-15)

- Software: Alegra, prueba gratuita. Plan Pro pendiente de contratar para la factura de mandato.
- La conexión MCP de Alegra no arrancó en las sesiones de Kiro Crew. Es solo de lectura. El token de la API se guardó como secreto `ALEGRA_API_TOKEN` y los agentes no lo ven.
- Hoja de trabajo: pestañas `Libro diario`, `Causacion y IVA` y `Plan 15 dic` en la hoja de caja.
- IVA 2026 de jul-ago y sep-oct: sin presentar a la fecha. Meta: presentar y pagar el 2026-12-17.

## Obligaciones tributarias locales y de otros tipos

- ICA y exógena municipal: Santiago de Cali.
- Sin empleados por ahora.
- Sin programa contable por ahora.

## Bancos

- Principal: Bold.
- También: Nequi y Bancolombia.

## Documentos y hojas de trabajo

- Hoja de caja en Google Sheets, id `1y4P5sQPpo9B2IK5V9ywCToC0j_KLIeieN2TgNhlvTn0`.
- Carpeta de Drive de soportes, id `1mN9-izFyPpa0RIgYBXnC23leyBdOdkID`.
- Carpeta de Drive de extractos, id `15MANyhkQj-oG5qGNx_siqZ4yEUqtFkci`.

## Límites de datos

- Este perfil no lleva datos personales de clientes. Los agentes no copian a este archivo datos de clientes, correos ni documentos de identidad.
- Cualquier cifra vigente (UVT, tarifas, calendario) se lee de la fuente oficial del año y no de este archivo.
