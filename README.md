# Juego de cartas coleccionables

Juego por turnos: el jugador consigue cartas mediante tiradas, forma un equipo de cinco y se enfrenta a un rival automático. Cada carta tiene habilidades propias; por ejemplo, **Furia** duplica su daño cuando a la carta le queda menos de la mitad de la vida.

Esta es la interfaz. La API está en [cartas-api](https://github.com/Dra825/cartas-api).

**Tecnologías:** Angular · Ionic · TypeScript

## Pantallas

- **Login:** entrar o crear un usuario.
- **Cartas:** ver la colección y montar el equipo.
- **Tienda:** comprar objetos con gemas.
- **Peleas:** combate por turnos contra el rival automático.

## Cómo arrancarlo

Necesitas Node.js.

```bash
npm install
npm start
```

Se abre en `http://localhost:4200`. Para jugar necesita la API en marcha; la dirección de la API está en la variable `url` de cada página.

Proyecto individual de 2.º de SMR.
