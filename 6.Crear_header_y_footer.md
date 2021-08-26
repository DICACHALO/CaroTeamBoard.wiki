**Importar los módulos con API desde la página de material y ubicarlos en los `imports` del archivo _frontend\src\app\app.module.ts_.**

1. Ir a la página https://material.angular.io/components/toolbar/overview y copiar la API de Tollbar:

`import {MatToolbarModule} from '@angular/material/toolbar';`

2. Ir a la página https://material.angular.io/components/button/api y copiar la API de Button:

` import {MatButtonModule} from '@angular/material/button'; `

3. Añadir en imports:
  `imports: [BrowserModule,AppRoutingModule,BrowserAnimationsModule,HttpClientModule,FormsModule,ReactiveFormsModule,MatToolbarModule,MatButtonModule],`

4. Ejecutar `ng serve`

5. Abrir el archivo _frontend\src\app\home\header\header.component.html_ y escribir la siguiente estructura:

![header](https://i.ibb.co/PZhXxRP/header.png)

6. Abrir el archivo _frontend\src\app\home\header\header.component.css_ y añadir los estilos personalizados:

![Header CSS](https://i.ibb.co/HD5W8Hh/header-css.png)

7. Para el caso del footer:

Nos ubicamos en el archivo _frontend\src\app\home\footer\footer.component.html_ y escribimos la siguiente estructura:

![footer](https://i.ibb.co/JHyqJRj/footer.png)

Añadimos el CSS correspondiente en frontend\src\app\home\footer\footer.component.css

![footer CSS](https://i.ibb.co/BKjb8PN/footer-css.png)

Se recomienda que en el CSS usemos colores en hexadecimal y no en RGB.

8. Los cambios se deben ir viendo automáticamente en el navegador en la ruta http://localhost:4200/