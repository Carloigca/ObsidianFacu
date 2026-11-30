[[DOM, virtualDOM y modelo MVVM]]

Resumen detallado y estructurado de los contenidos de las **clases 12_1, 12_2 y 13_3**, las cuales conforman el núcleo técnico de **Vue.js 3** y la arquitectura de frontend requerida para el desarrollo de la aplicación web
### **1. Clase 12_1: Introducción a Frameworks JS y Vue.js**

#### **A. Cambio de Arquitectura: Del Renderizado en el Servidor (SSR) a una SPA**

- **Decisión de diseño en el sistema**: Frente al modelo de microservicios o al monolito clásico, la arquitectura elegida para el proyecto consiste en **un backend en Flask + PostgreSQL con una API JSON y un frontend desacoplado en Vue** [cite: 62]. Esto permite que una misma API dé servicio a distintos clientes (el portal de gestión hospitalaria y el kiosco en tablets) [cite: 62].
- **SSR (Flask + Templates Jinja) vs. SPA (Vue + API Flask)**:
    - En **SSR**, cada acción o clic del usuario genera un nuevo requerimiento HTTP que obliga al servidor a compilar y retornar un documento HTML completo, recargando toda la ventana del navegador [cite: 65].
    - En una **Single Page Application (SPA)**, la aplicación se carga una sola vez [cite: 65]. **El estado vive en el navegador** y la comunicación se realiza mediante peticiones asincrónicas en segundo plano que intercambian datos exclusivamente en formato **JSON** [cite: 65]. Vue actualiza en la vista únicamente los elementos que cambiaron sin recargar la página [cite: 65].

#### **B. El problema fundamental del frontend**

- **"Keeping the UI in sync with the state is hard"**: En JavaScript tradicional (sin frameworks), los datos del programa y los nodos del DOM representan dos copias independientes de la misma información [cite: 65, 67].
- Cualquier mutación exige escribir código manual para alterar cada nodo del DOM involucrado (`createElement`, `appendChild`, `textContent`, `remove`) [cite: 66, 67].
- Una actualización olvidada no arroja error en la consola: simplemente deja visible información falsa o desactualizada en la pantalla, volviendo las aplicaciones complejas e inmanejables a medida que crecen [cite: 67].

#### **C. Características de Vue.js y Comparativa**

- **Framework Progresivo**: Diseñado por Evan You, puede integrarse incrementalmente desde enriquecer un HTML con un tag `<script>` hasta soportar SPAs complejas de gran escala [cite: 68, 70, 74].
- **Curva de aprendizaje suave y rendimiento**: Utiliza sintaxis de plantillas basada en HTML estándar con JavaScript y cuenta con un compilador que optimiza el renderizado [cite: 68, 70].
- **Comparación (Angular vs. React vs. Vue)**:
    - _Angular_: Framework completo, fuertemente tipado en TypeScript, detección de cambios pesada y curva de aprendizaje alta [cite: 68, 69].
    - _React_: Librería centrada en la interfaz de usuario que utiliza JSX y Virtual DOM; ruteo y estado dependen enteramente de terceros [cite: 68, 69].
    - _Vue_: Framework progresivo con templates HTML, reactividad integrada, Virtual DOM y soluciones oficiales estandarizadas para ruteo (`Vue Router`) y estado (`Pinia`) [cite: 68, 69].

#### **D. Patrón MVVM, Reactividad y Virtual DOM**

- **Patrón Model-View-ViewModel (MVVM)**:
    - **Model**: Los datos de la aplicación (objetos JavaScript planos) [cite: 72].
    - **View**: La interfaz visual representada en el DOM real [cite: 72].
    - **ViewModel**: La instancia de Vue, encargada de mantener la sincronización bidireccional mediante enlaces de datos (_Data Bindings_) y escuchas de eventos (_DOM Listeners_) [cite: 71, 72].
- **Virtual DOM**:
    - Modificar directamente el DOM del navegador es una operación costosa [cite: 72].
    - Vue mantiene una representación liviana del DOM en memoria [cite: 72]. Al cambiar el estado reactivo, se ejecuta la función de render compilada y el motor compara la nueva estructura con la anterior (_diffing_) para aplicar al DOM real únicamente las diferencias mínimas indispensables (_patch_) [cite: 72]. El compilador marca las partes estáticas para omitirlas durante la comparación [cite: 73].

#### **E. Entorno y Herramientas**

- **Vite y `create-vue`**: Configuración moderna de proyectos mediante el comando oficial de andamiaje:
    
    ```
    npm create vue@latest
    cd NOMBRE_PROYECTO
    npm install
    npm run dev
    ```
    
    Vite sustituye a herramientas anteriores (como Vue CLI basado en Webpack) ofreciendo un servidor de desarrollo veloz con reemplazo de módulos en caliente (_Hot Module Replacement - HMR_) [cite: 74, 100, 101].
- **Vue DevTools**: Extensión para navegadores que permite inspeccionar visualmente el árbol de componentes, ver el estado en tiempo real y editar variables para depurar sin recurrir a `console.log` [cite: 73, 78].

---

### **2. Clase 12_2: Directivas, Reactividad y Ciclo de Vida**

#### **A. Directivas Fundamentales**

Las directivas son atributos especiales con el prefijo `v-` que aplican comportamiento reactivo a los elementos del DOM [cite: 81]:

1. **`v-bind` (atajo `:`)**: Enlaza atributos HTML con variables de Vue (la interpolación con `{{ }}` no funciona en atributos) [cite: 81]. Ejemplo: `<span :title="mensaje">` [cite: 81, 82].
2. **Condicionales (`v-if`, `v-else-if`, `v-else` vs. `v-show`)**:
    - `v-if`: Agrega o destruye físicamente el nodo del árbol DOM según el valor booleano [cite: 82].
    - `v-show`: Mantiene siempre el elemento insertado en el DOM y únicamente conmuta la propiedad CSS `display: none` [cite: 82].
3. **Bucle `v-for`**: Itera sobre arreglos o listas [cite: 82, 83]. **Es fundamental incluir el atributo identificador único `:key`** (por ejemplo, `:key="producto.id"`), ya que permite al algoritmo del Virtual DOM rastrear la identidad de cada nodo y reutilizarlo eficientemente [cite: 83].
4. **Gestión de eventos (`v-on`, atajo `@`)**: Escucha eventos nativos del DOM (como `@click="metodo"`) y ejecuta funciones declaradas en el componente sin manipular el DOM manualmente [cite: 81, 83, 85].
5. **Enlace bidireccional (`v-model`)**: Sincroniza en tiempo real los controles de entrada de formularios (`<input>`, `<select>`, `<textarea>`) con el estado de JavaScript (_two-way data-binding_) [cite: 76, 85].

#### **B. Propiedades Computadas (`computed`) vs. Observadores (`watch`)**

- **`computed`**: Funciones reactivas que devuelven un valor calculado en base a otras variables de estado [cite: 86]. **Guardan su resultado en caché** y solo se vuelven a evaluar cuando alguna de sus dependencias reactivas cambia [cite: 86]. Evitan sobrecargar de lógica los templates [cite: 86].
- **`watch`**: Se utiliza para reaccionar ante cambios en los datos ejecutando **efectos secundarios** (disparar llamadas HTTP a una API, guardar datos en `localStorage`, etc.) [cite: 87].

#### **C. Ciclo de Vida de una Instancia/Componente**

Vue ejecuta _hooks_ automáticos en momentos clave de la existencia de un componente [cite: 79, 91]:

- **`created`**: Los datos reactivos ya están inicializados, pero aún no se ha creado ni insertado el DOM [cite: 79, 91]. Es el punto tradicional para solicitar datos a una API en Options API [cite: 88, 91].
- **`mounted` (u `onMounted`)**: El componente ya fue renderizado e insertado físicamente en el DOM [cite: 79, 91]. Ideal para interactuar con elementos, librerías externas o cargar datos en Composition API [cite: 91, 105, 112].
- **`beforeUpdate` / `updated`**: Se ejecutan antes y después de que Vue vuelva a renderizar y parchar el DOM ante una mutación de datos [cite: 91].
- **`unmounted` (u `onUnmounted`)**: El componente fue destruido y retirado del DOM [cite: 79, 91]. Se emplea para tareas de limpieza (remover _event listeners_, cancelar intervalos o _timers_) [cite: 79, 91, 108].

#### **D. Consumo de APIs en Vue: `fetch` vs. `axios`**

- Ambas opciones permiten consumir recursos de un backend [cite: 88, 89].
- **Ventajas de `axios` sobre `fetch`**: Realiza la transformación automática de respuestas a objetos JSON (sin necesidad del paso `.then(r => r.json())`), soporta interceptores globales para solicitudes y respuestas, y facilita la protección CSRF [cite: 89, 90].

---

### **3. Clase 13_3: Componentes, Ecosistema y Arquitectura SPA Avanzada**

#### **A. Arquitectura de Componentes y Regla de Comunicación**

- Permite dividir interfaces grandes en piezas pequeñas, reutilizables y auto-contenidas organizadas en forma de árbol jerárquico [cite: 93, 94].
- **Regla de oro: Props hacia abajo, eventos hacia arriba (_Props down, events up_)** [cite: 96, 97]:
    - **Props**: El componente padre transfiere datos hacia el hijo pasándolos como atributos [cite: 96, 98]. Las _props_ son estrictamente de solo lectura para el hijo [cite: 96].
    - **Eventos (`$emit`)**: El componente hijo nunca muta directamente las _props_; cuando ocurre una acción, emite un evento hacia arriba mediante `$emit('nombreEvento', datos)` [cite: 96, 98, 99]. Los eventos no burbujean por defecto: solo los escucha su componente padre directo [cite: 99].

#### **B. Single-File Components (SFC, archivos `.vue`)**

Frente a las desventajas de registrar componentes globales con `app.component` (nombres globales que colisionan, templates como strings sin resaltado y falta de soporte para estilos) [cite: 99], los SFC consolidan las tres capas en un solo archivo gestionado por Vite [cite: 100, 102]:

- `<script setup>`: Lógica JavaScript basada en Composition API [cite: 101, 102].
- `<template>`: Marcado y estructura HTML dinámico [cite: 102].
- `<style scoped>`: Reglas CSS encapsuladas localmente que no se filtran a otros componentes [cite: 102].

#### **C. Options API vs. Composition API**

- **Options API (estilo tradicional de Vue 2/3)**: La lógica se organiza en un objeto con opciones fijas (`data`, `methods`, `computed`, `watch`, _hooks_) y las propiedades se acceden mediante `this` [cite: 103, 104]. Resulta simple de leer inicialmente, pero fragmenta el código de una misma funcionalidad en componentes grandes [cite: 107, 110].
- **Composition API (estándar moderno con `<script setup>`)**: La lógica se agrupa por funcionalidad utilizando funciones reactivas (`ref`, `computed`, `onMounted`) [cite: 104, 105, 107].
    - **`ref` vs. `reactive`**:
        - `ref()`: Admite cualquier tipo de dato (primitivos, arreglos u objetos) [cite: 105]. En el script se manipula con `.value`, mientras que en el template se desenvuelve solo [cite: 105, 106]. **Es la opción recomendada por defecto** [cite: 106].
        - `reactive()`: Solo acepta objetos y no usa `.value`, pero pierde la reactividad si se reasigna o desestructura [cite: 105, 106].
    - **Macros de compilación**: `defineProps()` y `defineEmits()` se utilizan directamente sin necesidad de importarlas [cite: 106, 107].
- **Composables**: Funciones reutilizables que encapsulan estado reactivo y lógica (por convención comienzan con `use...`, como `useMouse`), reemplazando a los antiguos _mixins_ de forma clara y sin colisiones de nombres [cite: 108, 109].

#### **D. Formularios y Validación en el Cliente**

- Enlace de controles con `v-model` utilizando modificadores [cite: 114]:
    - `.trim`: Elimina espacios en blanco accidentales [cite: 114].
    - `.number`: Convierte cadenas a tipo numérico de JavaScript [cite: 115].
    - `.lazy`: Sincroniza al dispararse el evento `change` (salir del foco) en lugar de en cada pulsación (`input`) [cite: 115].
- Prevención de envíos nativos mediante `@submit.prevent` [cite: 114, 115].
- **Cálculo de errores reactivos**: Uso de propiedades computadas para validar formatos y deshabilitar botones (`:disabled="!valido || enviando"`) [cite: 116, 117, 118].
- **Accesibilidad y Estilos**: Uso del atributo `:aria-invalid="!!errores.campo"` para lectores de pantalla y selectores CSS [cite: 117, 118].
- Existencia de librerías especializadas como **FormKit**, **VeeValidate** o **Vuelidate** para automatizar mensajes y validaciones complejas [cite: 119, 120].
- **Principio de seguridad no negociable**: La validación en el cliente mejora la experiencia de usuario, pero el servidor backend siempre debe validar todas las entradas de forma independiente [cite: 118].

#### **E. Ruteo con Vue Router**

- Se configura en `src/router.js` importando `createRouter` y `createWebHistory` para gestionar la navegación en la SPA sin recargar la página [cite: 121, 122].
- **Estructura de rutas**: Se declaran objetos con `path`, `name`, `component`, carga diferida (_lazy loading_) mediante `() => import(...)`, y parámetros dinámicos (ej. `/pedidos/:id`) [cite: 122, 123].
- Componentes de navegación en plantillas:
    - `<router-link to="...">`: Crea enlaces que navegan dentro de la aplicación sin disparar un refresco de pantalla [cite: 124].
    - `<router-view />`: Marcador de posición dinámico donde se renderiza la vista correspondiente a la URL activa [cite: 124].

#### **F. Gestión de Estado Global con Pinia**

- **El problema del _Prop Drilling_**: En aplicaciones grandes, cuando múltiples componentes distantes en el árbol necesitan compartir información (como el usuario autenticado o el estado de la sesión), pasar datos por componentes intermedios que no los usan vuelve el código frágil e inmanejable [cite: 125].
- **Pinia**: Es la librería oficial recomendada para la gestión centralizada de estado reactivo (reemplazando a Vuex, que quedó en mantenimiento) [cite: 125].
- **Estructura de un Setup Store (`defineStore`)** [cite: 126]:
    - Variables con `ref()` representan el **State** (estado reactivo) [cite: 126].
    - Propiedades computadas con `computed()` representan los **Getters** [cite: 126].
    - Funciones estándar representan las **Actions** (métodos síncronos o asíncronos para mutar el estado) [cite: 126].
- **Consumo seguro en componentes**: Se desestructura el estado utilizando **`storeToRefs(store)`** para preservar la reactividad de Vue, mientras que las acciones se importan directamente [cite: 127].
