# Frontend-Mentor-dise-o-de-tarjeta-qr

## Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents


  - [Screenshot](#screenshot)
  - [My process](#my-process) 
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Author](#author)

### Screenshot

![](./ScreenshotFrontendMentorQRcodecomponent.png)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties


### What I learned

Ni experiencia aprendiendo en esta primera practica fue bastante amplia aprendi 
un poco de figma, pero en cuanto a la practica trate de ser lo mas semantico 
posible en cuanto al html, en el css utilice para el centrado del contenedor 
con la info del qr hice el centrado con position relative en el padre y position absolute en el hijo y las propiedades top: 50%; , left: 50%;
y  transform: translate(-50%, -50%);, se que con flexbox se haria mas sencillo
pero intente como primera practica resolverlo asi, en cuanto a lo reponsive 
no utilice media queries porque no le vi el caso la tarjeta es muy pequeña y facilmente se adapta a dispositivos moviles con su ancho predeterminado y en el caso del contenedor padre solo le agregue el ancho al 100% ya que usar este tipo de valores relativos ayuda a que el contenedor se adapte facilmente a cualquier dispositvo y como el contenedor solo tiene la tarjeta vi como una mejor opcion hacerlo asi, el archivo figma debo de decir que si me ayudo bastante para que el diseño me quedara lo mas parecido posible.Coloco el codigo HTML Y el CSS del centrado del contenedor 

```html

<div class="container">
      <div class="container-qr">
        <img src="images/image-qr-code.png" alt="">
   
              <h1>Improve your front-end skills by building projects</h1>

              <p>
                Scan the QR code to visit Frontend Mentor and take your coding skills to the next level
              </p>
      </div>
  </div>
```
```css
.container{
  width: 100%;
  height: 100vh;
  background-color: hsl(212, 45%, 89%);
  position: relative;
}

.container-qr{
  position: absolute;
  width: 320px;
  background-color: hsl(0, 0%, 100%);
  border-radius: 10px;
  padding: 1rem;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}    

```

### Continued development

Veo necesario el entender el diseño en figma para posteriormente llevarlo a
codigo HTML y CSS creo que es importante

## Author


- Frontend Mentor - [@chris91-ctrl](https://www.frontendmentor.io/profile/chris91-ctrl)


