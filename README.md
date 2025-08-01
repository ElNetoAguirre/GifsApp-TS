<div style="display: flex; justify-content: space-between; align-items:center;">
  <p align="center">
    <a href="https://www.angular.io/" target="blank">
      <img src="https://angular.io/assets/images/logos/angular/angular.svg" width="200" alt="Angular Logo"/>
    </a>
  </p>

  <p align="center">
    <a href="https://www.typescriptlang.org/" target="blank">
      <img src="public/typescript.svg" width="200" alt="TypeScript Logo"/>
    </a>
  </p>
</div>

# Gifs App

App **"Buscador de Gifs"**, con el cual podrás hacer búsquedas mediante peticiones HTTP a una API.

Cuenta con una barra lateral con el título de la aplicación, un enlace a la sección de **Trending** y otro de **Buscador**.

La seción de **Trending** muestra los gifs que estan en tendencia, incialmente hace una petición de 22 resultados, sin embargo, se agregó un scroll infinito, para que cuando te acerque al final de los gifs, se realice en automatico una nueva petición y se agregen los liguientes 22 gifs en tendencia, a demás, al cambiar de pagina y regresar, el scroll se muestra en donde te quedaste.

La sección de **Buscador** te permite buscar gifs por texto, mostrando solo 22 resultados para efectos practicos. Las búsquedas realizadas se guardarán en un pequeño historial (en el localstorage) y los resultados quedarán en el registro por lo que si haces **click** en el historial no se genera nuevamente la búsqueda.

La App se conecta a la API [Giphy](https://giphy.com/) mediante peticiones HTTP, por lo que si quieres hacer pruebas de la app, tendrás que generar una cuenta, crear una API Key y colocarla en un archivo llamado **environment.ts** en la ruta `src/environments/` y el contenido debe ser el siguiente:

```
export const environment = {
  production: true,
  companyName: "Gifs",
  companyName2: "App",
  companySlogan: "Maneja tus gifs",

  // ApiKeys
  giphyApiKey: "TU APIKEY",
  giphyUrl: "https://api.giphy.com/v1",
};
```

Algunos conceptos utilizados para la generación de ésta App, son:

| First Header  | Second Header |
| ------------- | ------------- |
| 1. LazyLoad.  | 13. Manejo de LocalStorage.  |
| 2. Separación de rutas.  | 14. Observables a Señales.  |
| 3. Rutas hijas.  | 15. Reutilización de componentes.  |
| 4. Variables de entorno de Angular.  | 16. Peticiones HTTP.  |
| 5. [Angular CLI](https://github.com/angular/angular-cli).  | 17. Manejo de caché.  |
| 6. inputs.  | 18. Mapeo de información.  |
| 7. Comunicación entre componentes.  | 19. Preservar estado del scroll.  |
| 8. RouterOutlets anidados.  | 20. Hacer scroll infinito.  |
| 9. Señales.  | 21. Diseño masonry.  |
| 10. Propiedades de componentes.  | 22. LocalStorage.  |
| 11. [TailwindCSS](https://tailwindcss.com/).  | 23. @ViewChild.  |
| 12. Manejo de rutas dinámicas.  | 24. Y más.  |

Este proyecto fue generado con [Angular CLI](https://github.com/angular/angular-cli) versión 20.1.1.

## Servidor de Desarrollo

Ejecuta `ng serve` para generar un servidor de desarrollo. Navega a `http://localhost:4200/`. La aplicación se recargará automáticamente si cambia alguno de los archivos de origen.
