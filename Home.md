
# 🧠 EasyRed 3.0 – Plataforma de Aprendizaje Colaborativo

## 📌 Descripción del Proyecto

**EasyRed 3.0** es una aplicación web que facilita la interacción entre estudiantes universitarios para formar grupos de estudio, resolver dudas académicas y fortalecer el aprendizaje colaborativo. La plataforma busca superar barreras como la incompatibilidad de horarios y diferencias en niveles de conocimiento mediante soluciones digitales accesibles y modernas.

---

## 🏗 Arquitectura del Proyecto

### 🔹 Visión General

El sistema permite a los usuarios:

- 🔍 Buscar compañeros de estudio con intereses similares.
- ⏰ Formar grupos automáticamente según disponibilidad horaria y nivel de conocimiento.
- 💬 Participar en foros o chats para resolver dudas académicas.
- 🤝 Construir redes de apoyo para mejorar el rendimiento académico.

### 🔹 Tecnologías Utilizadas

- **Frontend**: Vue.js + TailwindCSS  
- **Backend**: Laravel + Laravel Sanctum  
- **Base de Datos**: MySQL  
- **Gestión de Estado**: Pinia  
- **Almacenamiento Local**: localStorage

---

## 🔍 Análisis del Problema

### ❌ Problemática

Muchos estudiantes universitarios tienen dificultades para encontrar compañeros con quienes estudiar, compartir conocimiento y resolver dudas. Esto limita las oportunidades de aprendizaje colaborativo.

### ⚠️ Causas

- Falta de plataformas diseñadas para conectar estudiantes con intereses similares.
- Incompatibilidad de horarios para reunirse presencialmente.
- Dificultad para identificar el nivel de conocimiento de otros usuarios.

### 🎯 Efectos

- Resolución ineficiente de dudas académicas.
- Aislamiento académico.
- Dependencia exclusiva de docentes para aclarar conceptos.

### 👥 Población Afectada

Estudiantes universitarios que desean mejorar su rendimiento mediante el trabajo en equipo y el intercambio de conocimientos.

### 📍 Contexto de Aplicación

Universidades y plataformas de educación virtual donde se busca fomentar el aprendizaje colaborativo entre pares.

---

## 🏆 Importancia de la Solución

- 📚 Mejora la comprensión de conceptos.
- 📈 Potencia el rendimiento académico.
- 🤝 Fortalece habilidades blandas como liderazgo, comunicación y trabajo en equipo.

---

## 🚀 Funcionalidades Principales

- Registro y autenticación de usuarios (Laravel Sanctum).
- Búsqueda de compañeros según intereses comunes.
- Creación automática de grupos de estudio.
- Evaluación del nivel de conocimiento.
- Chat o foros integrados para discusión académica.
- Persistencia de sesión con `localStorage`.

---

## ⚙️ Guía de Instalación y Uso

### 🔹 Requisitos Previos

- Node.js y npm instalados.
- Servidor MySQL configurado.
- Entorno Laravel funcional.
- Laravel Sanctum configurado.

### 🔹 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/EasyRed_3.0.git
cd EasyRed_3.0

# Instalar dependencias (frontend)
npm install

# Ejecutar en modo desarrollo
npm run dev
