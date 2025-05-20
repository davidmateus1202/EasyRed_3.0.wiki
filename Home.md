
EasyRed 3.0 – Plataforma de Aprendizaje Colaborativo
📌 Descripción del Proyecto
EasyRed 3.0 es una aplicación web orientada a facilitar la interacción entre estudiantes universitarios para la formación de grupos de estudio, resolución de dudas y fortalecimiento del aprendizaje colaborativo. Esta plataforma busca superar barreras como la incompatibilidad de horarios y las diferencias en niveles de conocimiento mediante soluciones digitales modernas.

🏗 Arquitectura del Proyecto
🔹 Visión General
El sistema permite a los usuarios:

Buscar compañeros de estudio con intereses afines.

Formar grupos automáticamente según compatibilidad horaria y nivel de conocimiento.

Participar en foros o espacios de chat para resolver dudas académicas.

Construir redes de apoyo para mejorar el rendimiento académico.

🔹 Tecnologías Utilizadas
Frontend: Vue.js + TailwindCSS

Backend: Laravel + Laravel Sanctum (para autenticación)

Base de Datos: MySQL

Gestión de estado: Pinia

Almacenamiento local: localStorage para mantener sesiones

🔍 Análisis del Problema
❌ Problemática General
Los estudiantes universitarios enfrentan dificultades al intentar formar comunidades de estudio, especialmente por limitaciones como la falta de plataformas adecuadas, incompatibilidad horaria y dificultad para identificar compañeros con conocimientos similares.

⚠️ Causas Identificadas
Ausencia de herramientas digitales centradas en el trabajo colaborativo estudiantil.

Imposibilidad de coordinar encuentros presenciales por incompatibilidades horarias.

Falta de información sobre el nivel de conocimiento de otros estudiantes.

🎯 Efectos Derivados
Retardo en la resolución de dudas académicas.

Desmotivación por el aislamiento en el proceso de aprendizaje.

Dependencia excesiva del docente para aclarar conceptos.

👥 Población Afectada
Estudiantes universitarios de cualquier área del conocimiento que buscan potenciar su aprendizaje a través del trabajo en equipo.

📍 Contexto de Aplicación
Universidades y entornos educativos virtuales donde se requiere una herramienta efectiva para el acompañamiento académico entre pares.

🏆 Importancia de la Solución
EasyRed 3.0 ofrece beneficios clave:

Promueve la comprensión de conceptos mediante el diálogo entre estudiantes.

Mejora el rendimiento académico colectivo.

Fomenta habilidades blandas como comunicación, liderazgo y trabajo en equipo.

🚀 Funcionalidades Principales
Sistema de autenticación seguro con Laravel Sanctum.

Registro y login de usuarios con persistencia de sesión.

Búsqueda de compañeros de estudio por intereses comunes.

Creación automatizada de grupos según horarios compatibles.

Evaluación del nivel de conocimiento para formar grupos equilibrados.

Integración de foros o chats para interacción en tiempo real.

⚙️ Guía de Instalación y Uso
🔹 Requisitos Previos
Tener instalado Node.js y npm.

Servidor MySQL configurado.

Laravel y entorno de desarrollo PHP.

Configuración de Laravel Sanctum para autenticación.

🔹 Instalación
bash
Copiar
Editar
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/EasyRed_3.0.git
cd EasyRed_3.0

# Instalar dependencias frontend
npm install

# Ejecutar el entorno de desarrollo
npm run dev
📖 Documentación Técnica
🔹 Estructura del Código
bash
Copiar
Editar
📁 src/
 ┣ 📂 components/   # Componentes reutilizables como botones, alertas, formularios
 ┣ 📂 pages/        # Páginas como Login, Registro y Panel Principal
 ┣ 📂 stores/       # Gestión de estado con Pinia (UserStore, PosStore)
 ┣ 📂 services/     # Lógica para conectarse con la API
 ┗ 📂 assets/       # Archivos estáticos como imágenes y estilos
🔹 API Endpoints Clave
POST /api/v1/auth/login – Iniciar sesión

POST /api/v1/auth/register – Registrar usuario

GET /api/users – Obtener usuarios registrados

POST /api/groups – Crear grupos de estudio

📌 ¿Cómo Contribuir?
Haz un fork del repositorio.

Crea una nueva rama para tu funcionalidad:

bash
Copiar
Editar
git checkout -b feature-nueva
Haz commit de tus cambios:

bash
Copiar
Editar
git commit -m "Agregada nueva funcionalidad"
Envía un Pull Request.

📄 Licencia
Este proyecto se distribuye bajo la Licencia MIT.
Puedes usarlo, modificarlo y distribuirlo libremente siempre que se respeten los términos de la licencia.