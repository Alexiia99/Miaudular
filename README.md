# Miaudular

Diséñale a tu gato su propio rascador, en 3D y pieza a pieza. Cuando te guste, te llevas la lista de materiales y los pasos para montarlo de verdad.

**[Probar Miaudular](https://TU-USUARIO.github.io/miaudular/)**

## Qué se puede hacer

- Montar árboles, baldas de pared, puentes, casitas, camas, rampas y todo lo que se te ocurra
- Cambiar medidas, colores, telas y texturas de madera
- Dibujar plataformas con tu propia forma, con curvas y agujeros
- Hacer casitas de 3 a 8 paredes, con varias puertas, con o sin suelo y techo
- Empezar de cero o partir de una plantilla
- Recibir avisos si puede volcar, si un salto es muy alto o si algo se queda flotando
- Ver qué tienes que comprar, qué puedes hacer a mano y cómo se monta paso a paso
- Descargar tu diseño en un solo archivo y volver a abrirlo cuando quieras

No hay cuentas ni servidor. Los diseños se quedan en tu navegador o en el archivo que te descargas.

## Cómo está hecho

HTML, CSS y JavaScript, con [three.js](https://threejs.org/) (r128, por CDN) para el 3D. Sin frameworks, sin dependencias que instalar y sin build.

```
index.html         Portada
configurador.html  El editor en 3D
plantillas.js      Las plantillas que salen en la portada
gato.js            El modelo 3D del British
```

## Probarlo en local

```bash
git clone https://github.com/TU-USUARIO/miaudular.git
cd miaudular
python3 -m http.server 8000
```

Y abre `http://localhost:8000`. Hace falta conexión a internet para cargar three.js y las fuentes.

## Antes de construir nada

Miaudular no calcula cuánto peso aguanta un diseño. Los avisos, las medidas y las cantidades de materiales son orientativos. Ancla lo que sea alto, pasa un detector antes de taladrar y zarandéalo tú antes de soltar al gato.

## Créditos

- Modelo 3D del gato: [Sitting Cat (British Shorthair Blue Cat)](https://sketchfab.com/3d-models/sitting-catbritish-shorthair-blue-cat-ee5dcbdd0c2b4c33adf83d4c6708e6ae), en Sketchfab. Pertenece a su autor y conserva su propia licencia.
- three.js, licencia MIT.

---

Hecho por Alexia ♡ Ojalá construyas algo, y ojalá tu gato lo ignore y se meta en la caja.
