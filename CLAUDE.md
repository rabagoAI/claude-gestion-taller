# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Aplicación de gestión de talleres. Stack previsto: React + Vite + Tailwind CSS (frontend), FastAPI o Node.js (backend), Supabase (base de datos), desplegado en Vercel o Netlify.

## Comandos de desarrollo

> Actualizar esta sección cuando se inicialice el proyecto.

### Frontend (React + Vite)
```bash
npm install          # instalar dependencias
npm run dev          # servidor de desarrollo
npm run build        # build de producción
npm run preview      # previsualizar build
npm run lint         # ESLint
```

### Backend (FastAPI — si aplica)
```bash
pip install -r requirements.txt
uvicorn main:app --reload   # servidor de desarrollo
pytest                       # ejecutar tests
pytest tests/test_foo.py     # ejecutar un test concreto
```

## Arquitectura

Este repositorio está vacío. Actualizar este fichero con la arquitectura real cuando se inicialice el proyecto, incluyendo:

- Estructura de carpetas principal
- Cómo se conecta el frontend con el backend/Supabase
- Gestión del estado (Zustand, Context, etc.)
- Rutas principales de la aplicación
