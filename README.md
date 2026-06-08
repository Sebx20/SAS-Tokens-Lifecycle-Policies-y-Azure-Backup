Implementación de Estrategias de Almacenamiento Seguro, Gobernanza de Datos mediante Lifecycle Management y Resiliencia con Azure Backup

Introducción
Este proyecto demuestra el diseño y la implementación de una infraestructura de almacenamiento corporativa en la nube bajo los pilares de seguridad perimetral, control de acceso de privilegios mínimos, ciclo de vida automatizado y resiliencia ante pérdida de información. Utilizando los servicios de Microsoft Azure, se configuró una arquitectura de almacenamiento desacoplada mediante contenedores privados. Para validar la seguridad de la información, se implementaron firmas de acceso compartido (SAS Tokens) para mitigar la exposición pública de datos sensibles. Asimismo, se establecieron políticas de gobernanza que automatizan la transición de datos hacia capas frías para optimizar costos, e integración nativa con un almacén de recuperación centralizado para asegurar la disponibilidad operativa del negocio en escenarios de contingencia.

* Azure Resource Groups
* Azure Storage Accounts
* Azure Blob Containers.
* Azure Shared Access Signatures 
* Lifecycle Management Policies
* Azure Backup Vaults

Paso-A-Paso

Creación e inicialización del Grupo de Recursos principal denominado RG-STORAGE-LAB ubicado en la región East US. Este contenedor alojará de forma centralizada todos los componentes de datos, gobernanza y respaldo del laboratorio
<img width="397" height="359" alt="image" src="https://github.com/user-attachments/assets/844fb192-3b03-4495-b6c1-a572a04ef875" />

Despliegue de la cuenta de almacenamiento corporativa bajo el nombre global único staseguro2026 
<img width="474" height="269" alt="image" src="https://github.com/user-attachments/assets/090ed91d-274b-4654-8d09-369ba657fb72" />

Configuración del nivel de rendimiento en modalidad Standard y establecimiento de una política de replicación de costo optimizado mediante Locally redundant storage (LRS)
<img width="853" height="745" alt="image" src="https://github.com/user-attachments/assets/f48f02f1-bc18-4ca4-acb5-6a54cf398d88" />

Confirmación y auditoría visual en el portal de Azure del despliegue exitoso (Your deployment is complete), procediendo a la gestión directa del recurso
<img width="692" height="410" alt="image" src="https://github.com/user-attachments/assets/6ac8c3e8-8cc9-4cd3-bfd9-d6466cbb8f8c" />
<img width="853" height="745" alt="image" src="https://github.com/user-attachments/assets/86318613-4edf-46f8-9d5a-faa360d98ee9" />

Acceso a la sección de Containers dentro del servicio de Blobs para inicializar la estructura jerárquica de archivos.
<img width="731" height="781" alt="image" src="https://github.com/user-attachments/assets/b7958e94-ff82-48ae-8d3d-e71cb7dc655b" />

Creación de dos contenedores lógicos independientes para separar las cargas de trabajo según su confidencialidad:
documentos-privados: Destinado a la información confidencial de la organización.
archivos-backup: Destinado a la persistencia de las copias de seguridad del entorno.
<img width="777" height="249" alt="image" src="https://github.com/user-attachments/assets/824e0064-0923-4164-876d-ebb28907adb6" />

Carga segura (Upload blob) de un archivo documental de prueba denominado Guía de Maestría AZ-104_ Automatización y Estrategia de Casos de Estudio.docx dentro del contenedor privado.
<img width="1462" height="544" alt="image" src="https://github.com/user-attachments/assets/2b1b20a5-9202-4947-99b1-1ff7710d9b37" />

Extracción manual de la URL nativa del objeto binario directamente desde sus propiedades en el portal de Azure.
<img width="823" height="196" alt="image" src="https://github.com/user-attachments/assets/57252bed-fd1b-419d-9322-5d5d04686e7f" />

Validación de la Seguridad Perimetral: Intento de acceso directo al recurso desde un navegador externo. El sistema bloquea la petición y arroja un código de error XML de tipo PublicAccessNotPermitted, constatando empíricamente que la cuenta de almacenamiento rechaza conexiones anónimas no autorizadas.
<img width="1174" height="132" alt="image" src="https://github.com/user-attachments/assets/f03fa3ad-646c-48dd-85dd-d20f1486c170" />

Configuración de una ventana de tiempo estricta y acotada de validez (Start and expiry date/time), restringiendo los privilegios únicamente a operaciones de lectura (Read) sobre el protocolo seguro HTTPS
<img width="1467" height="799" alt="image" src="https://github.com/user-attachments/assets/f50ad6c2-e237-4ba6-bbb2-5cd9d9733e53" />

Generación de la URI securizada (Blob SAS URL). La inserción de esta dirección modificada con el token integrado en el navegador permite la descarga inmediata y exitosa del archivo, demostrando un control granular del acceso.
<img width="248" height="42" alt="image" src="https://github.com/user-attachments/assets/7c612cf9-548f-4555-b141-39740bfde7d4" />

Inicialización del motor de Lifecycle management en la sección de administración de datos de la cuenta staseguro2026.
<img width="1704" height="882" alt="image" src="https://github.com/user-attachments/assets/9bb1e79b-deb5-4a10-a09a-9e28509eac78" />

Configuración de una regla global de optimización financiera denominada regla-archivado-automatico aplicada a todos los bloques de datos (Base blobs) del entorno.
<img width="747" height="546" alt="image" src="https://github.com/user-attachments/assets/528bafa3-2bc1-4a66-811b-f4f2a64ed6f0" />

Establecimiento de la lógica de transición jerárquica por capas de rendimiento:

Fase 1 (Cool Tier): Migración automática a almacenamiento esporádico si el archivo no sufre modificaciones durante 30 días.
Fase 2 (Archive Tier): Migración automatizada a almacenamiento de archivo ultra barato si transcurren 90 días sin actividad.
Fase 3 (Depuración): Eliminación permanente y definitiva del objeto al rebasar los 365 días de inactividad para mitigar costos residuales.
<img width="733" height="530" alt="image" src="https://github.com/user-attachments/assets/243969a8-1724-4143-8bb6-3d642b7b0dd5" />

Búsqueda y localización del servicio Backup Vault dentro del catálogo global de recursos de Azure.
<img width="464" height="133" alt="image" src="https://github.com/user-attachments/assets/8d3a418f-6c00-482b-9993-55153a66d56f" />

Creación de un Almacén de Copias de Seguridad denominado rsv-backup-lab en la misma región geográfica (East US) y con redundancia de almacenamiento local para mantener coherencia en la arquitectura
<img width="626" height="569" alt="image" src="https://github.com/user-attachments/assets/8c6714e7-5eb6-4f27-a033-510a21778068" />
<img width="720" height="612" alt="image" src="https://github.com/user-attachments/assets/2d19b52f-7b8c-4de9-9299-c6e15f0cc802" />

Inicialización y creación de una directiva de copia de seguridad personalizada llamada PoliticaBackup orientada de manera exclusiva a la protección de datos en objetos binarios (Azure Blobs).
<img width="668" height="424" alt="image" src="https://github.com/user-attachments/assets/49f63043-cb77-41f6-8e61-f1902027e3d3" />

Configuración de la retención operacional en capas de almacenamiento de producción por un periodo continuo de 30 días (Default_OperationalStore).
Configuración de la política de respaldo en bóveda profunda (Vaulted backup), automatizando una tarea diaria a las 00:30 hrs para resguardar copias históricas inmutables durante 90 días en la capa estándar (Vault-standard), asegurando la resiliencia operativa total del negocio.
<img width="833" height="726" alt="image" src="https://github.com/user-attachments/assets/e8c1b3b9-e8dd-49cd-a9f5-5546a0589d54" />



