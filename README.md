# Training Portal

Una aplicación web fullstack para un portal de entrenamiento interactivo que permite a los usuarios gestionar cursos, módulos y su progreso de aprendizaje.

## 🚀 Tecnologías Utilizadas

### Backend

- **Java 17** con **Spring Boot 3.5.6**
- **Spring Data JPA** para persistencia de datos
- **PostgreSQL** como base de datos
- **MapStruct** para mapeo de objetos
- **Lombok** para reducir código boilerplate
- **SpringDoc OpenAPI** para documentación de API
- **Spring Boot Mail** para funcionalidades de email

### Frontend

- **Angular 20.3.0** con TypeScript
- **PrimeNG** para componentes UI
- **Tailwind CSS** para estilos
- **RxJS** para programación reactiva

## 📁 Estructura del Proyecto

```
fullstack/
├── backend/          # Aplicación Spring Boot
│   ├── src/main/java/com/training/backend/
│   │   ├── Config/           # Configuraciones (CORS, inicialización de datos)
│   │   ├── Controller/       # Controladores REST
│   │   ├── Dto/             # Data Transfer Objects
│   │   ├── Entity/          # Entidades JPA
│   │   ├── Exception/       # Manejo global de excepciones
│   │   ├── Mapper/          # Mappers con MapStruct
│   │   ├── Repository/      # Repositorios JPA
│   │   └── Services/        # Lógica de negocio
│   └── src/main/resources/
│       └── application.properties
└── frontend/         # Aplicación Angular
    └── src/app/
        ├── core/            # Configuraciones centrales
        └── features/        # Módulos funcionales
            ├── adminModule/ # Gestión administrativa
            ├── auth/        # Autenticación
            ├── courseModule/# Gestión de cursos
            ├── profile/     # Perfil de usuario
            └── share/       # Componentes compartidos
```

## 🛠️ Instalación y Configuración

### Prerrequisitos

- Java 17 o superior
- Node.js y npm (o bun)
- PostgreSQL
- Maven

### ⚠️ Configuración Importante - application.properties

**IMPORTANTE**: El archivo `application.properties` no está incluido en el repositorio por razones de seguridad para evitar exponer credenciales sensibles.

Debes crear tu propio archivo `backend/src/main/resources/application.properties` con la siguiente estructura:

```properties
# Configuración de la aplicación
spring.application.name=Training_Portal

# Configuración del servidor (opcional)
server.port=8080

# Configuración de base de datos PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/tu_base_de_datos
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.database=POSTGRESQL

# Configuración de email (Gmail)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=tu_email@gmail.com
spring.mail.password=tu_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

# Variables de entorno (recomendado para producción)
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/training_portal}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:admin}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:admin123}
```

### Configuración del Backend

1. **Clona el repositorio:**

   ```bash
   git clone <url-del-repositorio>
   cd Training_Portal
   ```

2. **Configura la base de datos PostgreSQL:**

   ```sql
   CREATE DATABASE training_portal;
   ```

3. **Crea el archivo application.properties** (ver sección anterior)

4. **Ejecuta el backend:**

   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

   O usando Maven instalado:

   ```bash
   mvn spring-boot:run
   ```

### Configuración del Frontend

1. **Instala las dependencias:**

   ```bash
   cd frontend
   npm install
   # o si usas bun:
   bun install
   ```

2. **Ejecuta la aplicación:**
   ```bash
   npm start
   # o con bun:
   bun start
   ```

## 🌐 URLs de Acceso

- **Frontend**: http://localhost:4200
- **Backend API**: http://localhost:8080
- **Documentación API (Swagger)**: http://localhost:8080/swagger-ui.html

## 🔧 Scripts Disponibles

### Backend

```bash
./mvnw clean compile          # Compilar
./mvnw test                   # Ejecutar tests
./mvnw spring-boot:run        # Ejecutar aplicación
```

### Frontend

```bash
npm start                     # Servidor de desarrollo
npm run build                 # Build para producción
npm run test                  # Ejecutar tests
npm run watch                 # Build en modo watch
```

## 📊 Funcionalidades Principales

- **Autenticación de usuarios** con manejo de sesiones
- **Gestión de cursos** y módulos de entrenamiento
- **Seguimiento de progreso** del usuario
- **Sistema de insignias**
- **Panel administrativo** para gestión de contenido
- **Notificaciones por email**
- **API REST** completamente documentada

## 🔒 Seguridad

- Las credenciales sensibles deben configurarse mediante variables de entorno
- El archivo `application.properties` está excluido del control de versiones
- Configuración de CORS para comunicación segura entre frontend y backend

## 📝 Notas Adicionales

- La aplicación usa **create-drop** para la base de datos en desarrollo
- Para producción, cambia `spring.jpa.hibernate.ddl-auto` a `update` o `validate`
- Asegúrate de configurar correctamente las credenciales de email para las funcionalidades de notificación
