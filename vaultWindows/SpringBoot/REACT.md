Crea el proyecto:

```
npm create vite@latest frontend -- --template react
```

Entra al proyecto:

```
cd frontend
```

Instala las dependencias:

```
npm install
```

Yo instalaría además:

```
npm install axios
```

Opcionalmente, si quieres una interfaz más rápida de construir:

```
npm install bootstrap
```

y en `main.jsx`:

```
import 'bootstrap/dist/css/bootstrap.min.css';
```

## 🚀 Paso 1: Crear el proyecto React

### 1.1 Abre una terminal (cmd o PowerShell) y navega a donde quieras crear el proyecto

bash

# Navega a la carpeta donde quieras crear el frontend
cd C:\Users\renox\OneDrive\Desktop
# Crea el proyecto React
npx create-react-app renox-frontend
# Entra a la carpeta
cd renox-frontend

### 1.2 Instala Bootstrap y Axios

bash

# Instala Bootstrap
npm install bootstrap react-bootstrap
# Instala Axios para hacer peticiones HTTP
npm install axios

### 1.3 Limpia los archivos innecesarios

Elimina estos archivos de `src/`:

- `App.test.js`
    
- `setupTests.js`
    
- `logo.svg`
    
- `reportWebVitals.js`
    

---

## 📁 Paso 2: Estructura del proyecto

Crea las siguientes carpetas dentro de `src/`:

text

src/
├── components/
│   ├── EmpleadoForm.js
│   ├── EmpleadoList.js
│   └── EmpleadoItem.js
├── services/
│   └── empleadoService.js
└── App.js