# Attack on Titan App

Aplicación web en React para explorar el universo de *Attack on Titan*. Consume la API pública de Attack on Titan y permite consultar personajes, ver el detalle de cada uno y enfrentar a los Nueve Titanes en duelos.

## Funcionalidades

- **Personajes:** lista y vista de detalle de cada personaje (especie, edad, altura, ocupación, residencia, estado, entre otros datos).
- **Duelo de Titanes:** selecciona dos titanes y compáralos según sus características.
- **Favoritos:** guarda tus personajes preferidos.
- **Colección:** consigue nuevos personajes y arma tu colección.
- **Usuario:** resumen de personajes capturados y favoritos.
- **Caché local:** los datos se guardan en el navegador para cargar más rápido y seguir funcionando si la API falla por un momento.

## Tecnologías

- React 19
- React Router
- Vite
- JavaScript (Fetch API, `localStorage`)
- Oxlint
- Netlify (despliegue)
- - Android: versión con WebView que carga la app web

## Cómo ejecutarlo

```bash
git clone https://github.com/Xstven/attack-on-titan-app.git
cd attack-on-titan-app
npm install
npm run dev
```

Luego abre `http://localhost:5173` en el navegador.

## Nota

Los datos vienen de una API pública externa (`api.attackontitanapi.com`). Si ese servicio no está disponible, la aplicación no puede cargar los personajes.

## Autor

Brayan Steven Largo Ramirez · [GitHub](https://github.com/Xstven) · [LinkedIn](https://www.linkedin.com/in/brayan-steven-largo-ramirez-a6147642a/)
