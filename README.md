# Sistema Contable (En Desarrollo) 📊💼

Un sistema de gestión contable y empresarial robusto. Actualmente, el núcleo del sistema abarca los módulos de **Contabilidad** y **Talento Humano**, los cuales se encuentran completamente integrados, dejando una base sólida y escalable para la futura implementación de los módulos de Compras, Inventarios y Ventas.

---

## 🚀 Características Principales

### 🔐 1. Login y Gestión de Usuarios y Roles
Toda la lógica de seguridad, control de accesos y gestión de usuarios está centralizada y optimizada desde la base de datos:
* **Seguridad por Procedimientos:** La creación, actualización de usuarios y el cambio de contraseñas se gestionan estrictamente a través de *Stored Procedures* (procedimientos almacenados).
* **Restricción de Registro:** Para crear un usuario en el sistema, es obligatorio que el empleado exista previamente y su cédula esté registrada en el módulo de Talento Humano.
* **Permisos Dinámicos:** La asignación de un rol y un departamento específico desde el área de talento humano influye directamente y en tiempo real sobre los accesos y permisos que el usuario tendrá dentro de la aplicación.

### 👥 2. Módulo de Talento Humano
Este módulo automatiza la administración del personal y su impacto financiero inmediato:
* **Gestión de Empleados:** Registro detallado de personal con validaciones estrictas automatizadas y comprobadas directamente a nivel de base de datos.
* **Roles de Pago:** Generación de roles de pago individuales aplicando descuentos y bonificaciones personalizadas. Estos cálculos impactan y alteran directamente los saldos de las cuentas contables correspondientes.
* **Asientos de Nómina:** Vista especializada que filtra y muestra exclusivamente los asientos contables generados de forma automática por la emisión de los roles de pago.

### 🧮 3. Módulo de Contabilidad
El motor financiero del sistema, diseñado bajo los fundamentos contables estándar:
* **Plan y Cuentas Contables:** Estructura jerárquica basada en los conceptos de mayorización para las cuentas principales y sus respectivos niveles (Activos, Pasivos, Patrimonio, Ingresos y Gastos). Sirve como base unificada para todo el ecosistema del software.
* **Asientos Contables:** Registro centralizado de movimientos económicos. Recibe la integración automática del módulo de Talento Humano y permite la creación manual de asientos. 
  * *Regla de Oro:* Todos los asientos exigen partida doble (deben estar estrictamente balanceados).
  * *Reportes:* Cuenta con soporte para la impresión de los asientos generados.
* **Balance General:** Muestra estados financieros detallados estructurados por períodos de tiempo específicos, permitiendo auditar la salud financiera de la empresa y detectar cualquier irregularidad.

### 🛠️ 4. Funciones de Administración e IT (Extras)
* **Acceso Total:** El perfil de administrador o TI cuenta con visibilidad global de todos los módulos existentes.
* **Módulo de Auditoría (Logs):** Una sección exclusiva de monitoreo donde se registran detalladamente todas las acciones y eventos realizados por los usuarios dentro del sistema.

---

## 🛠️ Próximos Pasos (Roadmap)
El sistema está diseñado para ser modular, lo que facilitará la futura incorporación de:
- [ ] Módulo de Compras
- [ ] Módulo de Inventarios (Stock)
- [ ] Módulo de Ventas y Facturación