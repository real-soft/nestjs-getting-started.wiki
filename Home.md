# Comenzando con NestJS
> ¿Por qué deberías considerar NestJS para tu próximo proyecto?

Esta es la primera parte de una serie en el marco Node.js conocido como NestJS. En este artículo, veremos por qué y cómo usar NestJS.

## Mi historia de Node.js

He estado usando Express.js desde 2015, y me encanta Express.js, está bien diseñado y podemos conectar cualquier biblioteca de JavaScript y usarla.

Fui desarrollador de .Net durante mucho tiempo y ahora trabajo con Angular. Extraño algunas cosas mientras trabajo con Express.js.

### Ecosistema **Angular** vs ecosistema **Node.js/Express.js** 

- **CLI**: Angular nos ofrece una **CLI** para comenzar fácilmente con un nuevo proyecto. Incluso en **.Net**, puedo crear una aplicación usando la **CLI**. Aunque hay muchos generadores disponibles, un **CLI** con **Express.js** habría sido una gran adición.

- **Arquitectura limpia**: **Express.js** no viene con ninguna arquitectura limpia definida, y por supuesto, no es el propósito de **Express.js**, ya que usted es libre de definir su propia arquitectura. Pero para una aplicación empresarial, prefiero algo que tenga una arquitectura limpia y bien definida.

- **Código compartido**: para una aplicación empresarial, es posible que necesitemos compartir el código entre múltiples aplicaciones o incluso **API**. En otros lenguajes de programación, esto se puede lograr usando bibliotecas. En **Express.js**, podemos crear un módulo **npm** y ponerlo a disposición a través de [Artifactory](https://jfrog.com/artifactory).

## **NestJS** al rescate
**NestJS** es un marco escrito sobre **Express.js**, y está escrito en **TypeScript**. Veamos algunas ventajas:

- **Soporte de TypeScript**: **NestJS** es compatible con **TypeScript**, lo que me hace sentir muy cómodo ya que he estado usando **TypeScript** durante mucho tiempo mientras trabajaba con **Angular**. También tiene la opción de elegir **JavaScript**.

- **Uso compartido de código**: **NestJS** admite la creación de bibliotecas y aplicaciones utilizando la **CLI**. Compartir el código se vuelve realmente fácil y se convierte en una excelente opción para aplicaciones empresariales.

- **Soporte monorepo**: Angular soporta monorepo, y comenzando con la _Versión 6_, **NestJS** viene con soporte monorepo.

- **Ruta de aprendizaje**: Otra cosa que me gusta de **NestJS** es que si vienes de un entorno **.Net** o **Java** y tienes una idea sobre la creación de **API**, **NestJS** es fácil de aprender. Además, si eres un desarrollador **Angular**, te sentirás como en casa ya que sigue el mismo **_patrón modular_**.

- **Soporte de Fastify**: **NestJS** usa **ExpressJS** como marco predeterminado, pero también tiene soporte para **Fastify** y se puede configurar fácilmente.

## Arquitectura
Si tengo que definir la arquitectura de la **API** creada con **NestJS**, así es como se ve: tenemos un módulo raíz disponible, que se usará para configurar proveedores de bases de datos, definir el controlador, agregar middleware, agregar pipe's y guard's, y para proporcionar servicios.
![](https://miro.medium.com/max/864/1*a3Tny9DwSI90zsfQtBgJDQ.jpeg)

También podemos tener un módulo para cada controlador. Veremos cómo lograr eso en las próximas piezas. Una vez que nuestro módulo recibe una solicitud, será redirigido al controlador respectivo (que manejará la solicitud). El servicio es opcional, pero deberíamos intentar utilizarlo para seguir el _principio de responsabilidad única_ (**SRP**).

