# carlosvlone.github.io
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Caída Libre - Todo lo que necesitas saber</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Montserrat', Arial, sans-serif;
      background: #f7f7fa;
      color: #222;
      margin: 0;
      line-height: 1.6;
    }
    header {
      text-align: center;
      padding: 3em 1em 2em 1em;
      background: #fff;
      box-shadow: 0 2px 6px #eee;
    }
    header h1 {
      font-size: 2.5em;
      margin-bottom: 0.3em;
      font-weight: 700;
      color: #1877f2;
    }
    header p {
      font-size: 1.1em;
      color: #555;
      max-width: 500px;
      margin: 0 auto;
    }
    .tabs {
      display: flex;
      flex-wrap: wrap;
      background: #fff;
      border-bottom: 1px solid #e4e6eb;
      margin-bottom: 2em;
    }
    .tab-label {
      padding: 1em 2em;
      cursor: pointer;
      flex: 1;
      text-align: center;
      font-weight: 500;
      color: #1877f2;
      transition: background 0.15s;
      border-right: 1px solid #e4e6eb;
      background: #f7f7fa;
    }
    .tab-label:last-child {
      border-right: none;
    }
    input[name="tabset"] {
      display: none;
    }
    .tab-content {
      display: none;
      padding: 2em 1em;
      background: #fff;
      border-radius: 6px;
      max-width: 650px;
      margin: 0 auto 2em auto;
      box-shadow: 0 2px 12px #eee;
    }
    #tab1:checked ~ .tabs #label1,
    #tab2:checked ~ .tabs #label2,
    #tab3:checked ~ .tabs #label3,
    #tab4:checked ~ .tabs #label4,
    #tab5:checked ~ .tabs #label5,
    #tab6:checked ~ .tabs #label6 {
      background: #e9f0fa;
      color: #0a3a7e;
      border-bottom: 2px solid #1877f2;
    }
    #tab1:checked ~ #content1,
    #tab2:checked ~ #content2,
    #tab3:checked ~ #content3,
    #tab4:checked ~ #content4,
    #tab5:checked ~ #content5,
    #tab6:checked ~ #content6 {
      display: block;
      animation: fadeIn 0.6s;
    }
    @keyframes fadeIn {
      from { opacity: 0;}
      to { opacity: 1;}
    }
    @media(max-width: 600px){
      .tabs { flex-direction: column; }
      .tab-label { border-right: none; border-bottom: 1px solid #e4e6eb; }
      .tab-label:last-child { border-bottom: none; }
      .tab-content { padding: 1em 0.5em; }
      header h1 { font-size: 1.5em; }
    }
    figure { margin: 2em 0; text-align: center;}
    figcaption { font-size: 0.9em; color: #666;}
    .formula {
      font-family: 'Inconsolata', monospace;
      background: #e9f0fa;
      padding: 0.8em 1.2em;
      border-radius: 5px;
      box-shadow: 0 2px 8px #e4e6eb;
      display: inline-block;
      margin: 1em 0;
      font-size: 1.1em;
    }
    .references {
      font-size: 0.92em;
      color: #333;
      list-style-type: decimal;
      padding-left: 2em;
    }
    .video-wrapper {
      position:relative;
      padding-bottom:56.25%;
      height:0;
      overflow:hidden;
      margin-top:1.2em;
      margin-bottom:2em;
    }
    .video-wrapper iframe {
      position:absolute;
      top:0;
      left:0;
      width:100%;
      height:100%;
      border:0;
    }
    .definicion {
      background: #e9f0fa;
      border-left: 5px solid #1877f2;
      font-style: italic;
      padding: 1em;
      margin: 1em 0 2em 0;
    }
    .box {
      background: #f0f6fb;
      border-radius: 6px;
      padding: 1em 1.6em;
      margin-bottom: 2em;
      border-left: 3px solid #1877f2;
    }
    code {
      background: #e9f0fa;
      border-radius: 3px;
      padding: 0.14em 0.5em;
      font-family: Inconsolata, monospace;
    }
    table {
      border-collapse: collapse;
      width: 95%;
      margin: 1.5em auto;
    }
    td, th {
      border: 1px solid #e4e6eb;
      padding: 0.5em 0.8em;
      text-align: left;
    }
    th {
      background: #e9f0fa;
    }
  </style>
</head>
<body>
  <header>
    <h1>Caída Libre: Movimiento, Aplicaciones y Ejemplos Claves</h1>
    <p>
      Descubre por qué la <strong>caída libre</strong> es fundamental en física e ingeniería. Aquí aprenderás sobre este fenómeno, sus fórmulas empleadas, ejemplos, aplicaciones industriales y cómo impacta nuestra vida diaria, explicado de forma clara y profunda.
    </p>
  </header>
  <!-- Tab selectors -->
  <input type="radio" name="tabset" id="tab1" checked>
  <input type="radio" name="tabset" id="tab2">
  <input type="radio" name="tabset" id="tab3">
  <input type="radio" name="tabset" id="tab4">
  <input type="radio" name="tabset" id="tab5">
  <input type="radio" name="tabset" id="tab6">
  <div class="tabs">
    <label class="tab-label" id="label1" for="tab1">Introducción</label>
    <label class="tab-label" id="label2" for="tab2">Teoría & Fórmulas</label>
    <label class="tab-label" id="label3" for="tab3">Aplicaciones</label>
    <label class="tab-label" id="label4" for="tab4">Ejemplos Prácticos</label>
    <label class="tab-label" id="label5" for="tab5">Material Visual</label>
    <label class="tab-label" id="label6" for="tab6">Conclusión y Referencias</label>
  </div>

  <!-- Tab 1: Introducción -->
  <section class="tab-content" id="content1">
    <h2>¿Qué es la caída libre?</h2>
    <div class="definicion">
      <strong>La caída libre</strong> es el movimiento de un objeto bajo la acción exclusiva de la gravedad, sin resistencia del aire ni fuerzas externas, siguiendo un trayecto vertical hacia el centro de la Tierra.
    </div>
    <p>Por ejemplo: Si dejamos caer una pelota desde una torre muy alta, y asumimos que no hay aire ni viento (un experimento ideal), la pelota solo será acelerada por la gravedad. Este fenómeno permite calcular cómo, cuándo y a qué velocidad caerán los objetos, y se utiliza ampliamente en todo tipo de industrias.</p>
    <div class="box">
      <b>Dato:</b> ¿Sabías que entender la caída libre permite diseñar sistemas de protección en construcción, calcular rutas de aterrizaje de sondas espaciales, e incluso planificar experimentos en física moderna?
    </div>
  </section>
  
  <!-- Tab 2: Teoría y Fórmulas -->
  <section class="tab-content" id="content2">
    <h2>Fundamento Teórico</h2>
    <p>
      En la caída libre, un objeto parte de cierta altura <strong>h</strong>, y su aceleración es constante e igual a la gravedad (<b>g</b>). Ignorando la resistencia del aire, todas las masas, sin importar su peso, experimentan la misma aceleración.
    </p>
    <p>
      <b>Valor de la aceleración gravitacional en la Tierra:</b> <code>g ≈ 9.81 m/s²</code>
    </p>
    <h3>Fórmulas Esenciales</h3>
    <div class="formula">
      <b>Posición en función del tiempo:</b><br>
      h = h<sub>0</sub> + v<sub>0</sub>t - (1/2)gt²
      <br>
      <b>Si parte del reposo (v<sub>0</sub> = 0):</b><br>
      h = h<sub>0</sub> - (1/2)gt²
      <br><br>
      <b>Velocidad en cualquier instante:</b><br>
      v = v<sub>0</sub> - gt
      <br>
      <b>Desde el reposo:</b><br>
      v = -gt
      <br><br>
      <b>Tiempo de caída desde altura h<sub>0</sub>:</b><br>
      t = √(2h<sub>0</sub>/g)
      <br><br>
      <b>Velocidad final al llegar al suelo:</b><br>
      v<sub>f</sub> = √(2gh<sub>0</sub>)
    </div>
    <h4>Tabla de Variables</h4>
    <table>
      <tr><th>Símbolo</th><th>Nombre</th><th>Unidad</th></tr>
      <tr><td>h</td><td>Altura (posición vertical)</td><td>m (metros)</td></tr>
      <tr><td>h<sub>0</sub></td><td>Altura inicial</td><td>m (metros)</td></tr>
      <tr><td>v</td><td>Velocidad en tiempo t</td><td>m/s</td></tr>
      <tr><td>v<sub>0</sub></td><td>Velocidad inicial</td><td>m/s</td></tr>
      <tr><td>g</td><td>Aceleración de la gravedad</td><td>m/s²</td></tr>
      <tr><td>t</td><td>Tiempo de caída</td><td>s (segundos)</td></tr>
    </table>
    <h4>Aspectos Clave</h4>
    <ul>
      <li>En la vida real, el aire sí influye, pero estas fórmulas suponen que no hay fricción (condición ideal).</li>
      <li>Todos los objetos, desde una sandía hasta una hoja de papel, caen igual de rápido en vacío; esto lo demostró Galileo Galilei.</li>
    </ul>
  </section>
  
  <!-- Tab 3: Aplicaciones -->
  <section class="tab-content" id="content3">
    <h2>Aplicaciones industriales y cotidianas</h2>
    <ul>
      <li>
        <strong>Construcción:</strong><br>
        Calcular el tiempo y velocidad de caída de herramientas o materiales para diseñar protecciones (ejemplo: redes de seguridad, detectores de caída).
      </li>
      <li>
        <strong>Ingeniería Mecánica:</strong><br>
        Fabricar sistemas automatizados donde las piezas caen por gravedad, optimizando tiempos y distancias.
      </li>
      <li>
        <strong>Seguridad laboral:</strong><br>
        Evaluar los riesgos en obras para prevenir accidentes. Si algo cae desde determinada altura, se puede calcular el daño potencial.
      </li>
      <li>
        <strong>Industria Aeroespacial:</strong><br>
        Predicción de trayectorias y aterrizajes de cápsulas, cohetes o sondas, haciendo indispensable el conocimiento de la caída libre en cálculos orbitales.
      </li>
      <li>
        <strong>Física Experimental:</strong><br>
        Experimentos para comprobar leyes de Newton, desarrollo de sensores y tecnología de cámaras rápidas para estudiar caídas.
      </li>
    </ul>
    <figure>
      <img src="https://lh3.googleusercontent.com/-_FVzouXDK6E/YXyq2Idy70I/AAAAAAAAAAM/ronFX6z2EvgJa5TXjHBUt8P1Lttx58IWgCLcBGAsYHQ/image.png" width="320" alt="Diagrama de caída libre">
      <figcaption>Ilustración de movimiento bajo gravedad.</figcaption>
    </figure>
  </section>
  
  <!-- Tab 4: Ejemplos -->
  <section class="tab-content" id="content4">
    <h2>Ejemplos prácticos resueltos</h2>
    <h3>Ejemplo 1: Tiempo de caída de una herramienta</h3>
    <p>
      <em>Problema:</em><br>
      ¿Cuánto tarda en caer una llave desde una altura de 30 metros?
    </p>
    <p>
      <em>Solución:</em><br>
      <strong>Fórmula:</strong> t = √(2h/g)
      <br>
      <strong>Datos:</strong> h = 30 m, g = 9.81 m/s²
      <br>
      <strong>Cálculo:</strong> t = √(2 × 30 / 9.81) ≈ √(60 / 9.81) ≈ √6.116 ≈ <b>2.47 s</b>
      <br>
      <strong>Respuesta:</strong> La llave tardará aproximadamente 2.47 segundos en llegar al suelo.
    </p>
    <hr>
    <h3>Ejemplo 2: Velocidad final al llegar al suelo</h3>
    <p>
      <em>Problema:</em><br>
      ¿A qué velocidad impacta una piedra que cae desde 15 metros?
    </p>
    <p>
      <strong>Fórmula:</strong> v<sub>f</sub> = √(2gh)
      <br>
      <strong>Datos:</strong> h = 15 m, g = 9.81 m/s²
      <br>
      <strong>Cálculo:</strong> v<sub>f</sub> = √(2 × 9.81 × 15) = √(294.3) ≈ <b>17.15 m/s</b>
    </p>
    <hr>
    <h3>Ejemplo 3: Comparación pluma y bola en vacío</h3>
    <p>
      <em>Situación:</em><br>
      Si se sueltan una pluma y una bola metálica desde la misma altura dentro de una cámara de vacío (sin aire), ambas llegan al suelo al mismo tiempo, porque solo la gravedad actúa.
    </p>
    <figure>
      <img src="https://reencontrate.guru/wp-content/uploads/2021/06/pluma-bola.jpg" width="320" alt="Pluma y bola en vacío">
      <figcaption>Experimento famoso con pluma y bola, ambas caen igual en vacío.</figcaption>
    </figure>
    <hr>
    <h3>Ejemplo 4: Altura a partir del tiempo</h3>
    <p>
      <em>Problema:</em><br>
      Un objeto tarda 3 segundos en caer. ¿Desde qué altura se soltó?
    </p>
    <p>
      <strong>Fórmula:</strong> h = (1/2)gt²
      <br>
      <strong>Cálculo:</strong> h = 0.5 × 9.81 × (3²) = 0.5 × 9.81 × 9 = 4.905 × 9 = <b>44.145 m</b>
    </p>
  </section>
  
  <!-- Tab 5: Visuales -->
  <section class="tab-content" id="content5">
    <h2>Material visual de apoyo</h2>
    <figure>
      <img src="https://image4.slideserve.com/1253399/ecuaciones-de-ca-da-libre-l.jpg" width="300" alt="Diagrama y ecuaciones de caída libre">
      <figcaption>Ecuaciones de caída libre (posición y velocidad).</figcaption>
    </figure>
    <div class="video-wrapper">
      <iframe src="https://www.youtube.com/embed/it8qb20BkC8" allowfullscreen title="Video explicativo de caída libre"></iframe>
    </div>
    <figure>
      <img src="https://i.pinimg.com/originals/f3/80/c7/f380c7366e3717b3f72a5c7a23fdfbf7.jpg" width="320" alt="Gráfica de velocidad respecto al tiempo">
      <figcaption>Gráfica de velocidad aumentándose linealmente con el tiempo.</figcaption>
    </figure>
    <figure>
      <img src="https://mistergif.com/media/2/caida-libre-16308.gif" width="200" alt="GIF caída libre">
      <figcaption>Simulación visual de una caída libre real.</figcaption>
    </figure>
  </section>

  <!-- Tab 6: Conclusión y Referencias -->
  <section class="tab-content" id="content6">
    <h2>Conclusión</h2>
    <p>
      La caída libre es uno de los primeros conceptos que se aprenden en física, pero su aplicación va mucho más allá del aula. Permite salvar vidas, diseñar sistemas industriales y entender fenómenos naturales desde una perspectiva científica y técnica. Dominarla con rigor y claridad es esencial tanto para quienes estudian como para quienes trabajan en ingeniería y tecnología.
    </p>
    <h3>Referencias (APA)</h3>
    <ol class="references">
      <li>Serway, R., & Jewett, J. (2018). Physics for Scientists and Engineers (10th ed.). Cengage Learning.</li>
      <li>Tipler, P. A., & Mosca, G. (2007). Physics for Scientists and Engineers (6th ed.). W.H. Freeman.</li>
      <li>Salles, F., & Galindo, A. (2012). Física Universitaria: Vol. 1 (13a ed.). Pearson Educación.</li>
      <li>Galileo Galilei. Discorsi e dimostrazioni matematiche (1638).</li>
      <li>Wikipedia contributors. (2024). Caída Libre. En Wikipedia, La Enciclopedia Libre. Recuperado de <a href="https://es.wikipedia.org/wiki/Ca%C3%ADda_libre" target="_blank">https://es.wikipedia.org/wiki/Ca%C3%ADda_libre</a></li>
    </ol>
    <br>
  </section>
</body>
</html>
