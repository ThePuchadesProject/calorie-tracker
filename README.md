<div align="center">
  <img src="./public/favicon.svg" alt="Calorie Tracker logo" width="64" />
  <h1>Calorie Tracker</h1>
  <p><a href="#english">English</a> | <a href="#español">Español</a></p>
</div>

<p align="center">
  <img src="./docs/screenshots/calorietracker_1.png" alt="Calorie Tracker" width="85%" />
</p>

---

<a name="english"></a>

## English

Calorie and exercise tracking web application built with React, TypeScript, Tailwind CSS, and Vite.

**Live Demo:** [calorietracker.thepuchadesproject.com](https://calorietracker.thepuchadesproject.com)

### What the project does

This application lets users log their daily meals and workouts, edit or delete entries, and monitor the balance between calories consumed and calories burned. It is focused on clean global state management using `useReducer` combined with the **Context API** (`ActivityContext`), a custom hook (`useActivity`), and automatic persistence in `localStorage` without prop drilling.

### Tech Stack

* **Library:** React 19
* **Language:** TypeScript
* **Styling & Icons:** Tailwind CSS v4 (`@tailwindcss/vite`), Heroicons
* **State & Persistence:** React Context API, `useReducer`, `localStorage`
* **Utilities & Development Tools:** uuid, Vite, Oxlint

### Roadmap

- [x] Initial project setup and responsive layout with Vite, React 19, TypeScript, and Tailwind CSS
- [x] Activity categories (`Food` and `Exercise`) and TypeScript type definitions
- [x] Activity entry form with input validation and unique ID generation (`uuid`)
- [x] Global state management with `useReducer`, Context API, and custom hook (`useActivity`)
- [x] Activity list with edit, delete, and app reset actions
- [x] Calorie summary displaying consumed, burned, and net calories
- [x] Automatic data persistence with `localStorage`

### Local Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ThePuchadesProject/calorie-tracker.git
   cd calorie-tracker
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```
   The application will run locally at `http://localhost:5173`. You can also build for production with `npm run build`, preview the build with `npm run preview`, or run the linter with `npm run lint`.

---

<a name="español"></a>

## Español

Aplicación web para el seguimiento de calorías y ejercicios desarrollada con React, TypeScript, Tailwind CSS y Vite.

**Demo en vivo:** [calorietracker.thepuchadesproject.com](https://calorietracker.thepuchadesproject.com)

### Qué hace el proyecto

Esta aplicación permite a los usuarios registrar sus comidas y entrenamientos diarios, editar o eliminar registros y controlar el balance entre las calorías consumidas y quemadas. El proyecto se centra en una gestión limpia del estado global mediante `useReducer` combinado con la **Context API** (`ActivityContext`), un custom hook (`useActivity`) y persistencia automática en `localStorage` sin prop drilling.

### Tech Stack

* **Librería:** React 19
* **Lenguaje:** TypeScript
* **Estilos e Iconos:** Tailwind CSS v4 (`@tailwindcss/vite`), Heroicons
* **Estado y Persistencia:** React Context API, `useReducer`, `localStorage`
* **Utilidades y Herramientas de desarrollo:** uuid, Vite, Oxlint

### Roadmap

- [x] Configuración inicial del proyecto y diseño adaptable con Vite, React 19, TypeScript y Tailwind CSS
- [x] Categorías de actividad (`Food` y `Exercise`) y definiciones de tipos en TypeScript
- [x] Formulario de registro de actividades con validación de datos e IDs únicos (`uuid`)
- [x] Gestión global del estado con `useReducer`, Context API y custom hook (`useActivity`)
- [x] Listado de actividades con opciones para editar, eliminar y reiniciar la aplicación
- [x] Resumen de calorías consumidas, quemadas y diferencial neto
- [x] Persistencia automática de datos con `localStorage`

### Instalación local

1. Clona este repositorio:
   ```bash
   git clone https://github.com/ThePuchadesProject/calorie-tracker.git
   cd calorie-tracker
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible localmente en `http://localhost:5173`. También puedes generar la build de producción con `npm run build`, previsualizarla con `npm run preview` o ejecutar el linter con `npm run lint`.

---

## Author / Autor

* **The Puchades Project** - [thepuchadesproject.com](https://thepuchadesproject.com)
