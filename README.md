GestionaConce
Roles del grupo:
-Brayan Vargas(Jefe y coordinador de proyecto)
-Joaquin Vargas (IU/UX)
-Samuel Jara(FrontEnd)

## 📋 Descripción

**GestionaConce** nace para reemplazar el registro manual de horarios de lavandería por una plataforma digital accesible y clara. Permite optimizar el uso de la lavadora comunitaria, evitando la pérdida de cupos y reduciendo las consultas presenciales en conserjería.

El sistema cuenta con dos vistas diferenciadas según el perfil de usuario:

* **Residentes (Vista pública):** Pueden consultar en tiempo real los bloques horarios disponibles y ocupados de la semana (bloques de 2 horas, de 08:00 a 22:00) sin necesidad de iniciar sesión.
* **Conserjería (Panel de gestión):** Mediante inicio de sesión exclusivo, el conserje puede asignar cupos a un departamento, agregar observaciones, editar reservas existentes y liberar bloques.

### Funcionalidades principales
* **Calendario semanal interactivo:** Navegación rápida entre semanas (semana anterior, siguiente o selector de fecha).
* **Panel de estado:** Visualización del estado operativo de la lavadora principal.
* **Gestión de cupos:** Asignación de departamento y observaciones opcionales por bloque horario.
* **Alerta de disponibilidad:** Aviso automático cuando todos los cupos de la semana se encuentran ocupados (`"No existen cupos disponibles para esta semana"`).
* **Diseño responsivo:** Interfaz adaptable a computadores y dispositivos móviles utilizando Bootstrap 5.

### Tecnologías utilizadas
* **HTML5** y **CSS3** (CSS Grid para la grilla horaria).
* **JavaScript (Vanilla)** para la lógica del calendario, gestión de estados y modales.
* **Bootstrap 5.3.2** (vía CDN) para estilos, diseño responsivo y componentes interactivos.
