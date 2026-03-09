# TECNO-PEDRO
diagrama de flujos-grupo 3
<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>DIAGRAMA DE FLUJO</title>

<style>

/* FONDO GENERAL */

body{
margin:0;
font-family: 'Orbitron', Arial, sans-serif;
background: linear-gradient(135deg,#020024,#090979,#000000);
color:#ffffff;
}

/* ENCABEZADO FUTURISTA */

header{
text-align:center;
padding:40px;
background: rgba(0,0,0,0.6);
border-bottom:2px solid cyan;
box-shadow:0 0 20px cyan;
}

header h1{
font-size:40px;
color:cyan;
text-shadow:0 0 10px cyan, 0 0 20px cyan;
}

/* MENÚ */

nav{
text-align:center;
padding:15px;
background:#000;
}

nav a{
color:morado;
margin:15px;
text-decoration:none;
font-size:18px;
transition:0.3s;
}

nav a:hover{
color:#00ffea;
text-shadow:0 0 10px #00ffea;
}

/* SECCIONES */

section{
margin:30px;
padding:30px;
background:rgba(0,0,0,0.7);
border-radius:10px;
box-shadow:0 0 20px rgba(0,255,255,0.3);
}

/* TARJETAS */

.card{
background:#111;
padding:20px;
border-radius:10px;
border:1px solid cyan;
box-shadow:0 0 10px cyan;
}

/* BOTONES FUTURISTAS */

button{
background:transparent;
color:cyan;
border:2px solid cyan;
padding:12px 25px;
border-radius:5px;
cursor:pointer;
font-size:16px;
transition:0.3s;
}

button:hover{
background:cyan;
color:black;
box-shadow:0 0 15px cyan;
}

/* DIAGRAMA */

.box{
background:black;
color:cyan;
padding:15px 30px;
border:2px solid cyan;
border-radius:10px;
cursor:pointer;
transition:0.3s;
}

.box:hover{
box-shadow:0 0 20px cyan;
transform:scale(1.05);
}

/* INPUT */

input{
background:#000;
border:1px solid cyan;
color:white;
padding:10px;
border-radius:5px;
}

/* PIE DE PAGINA */

footer{
text-align:center;
padding:20px;
background:black;
border-top:2px solid cyan;
box-shadow:0 0 20px cyan;
}

</style>

</head>

<body>

<header>

<h1>Proyecto: Diagramas de Flujo</h1>

<p>Página interactiva educativa</p>

</header>

<nav>

<a href="#inicio">Inicio</a>
<a href="#concepto">Concepto</a>
<a href="#partes">Partes</a>
<a href="#diagrama">Diagrama</a>
<a href="#actividad">Actividad</a>

</nav>

<section id="inicio">

<h2>Introducción</h2>

<p>
.Introducción a los diagramas de flujo

Los diagramas de flujo son representaciones gráficas que muestran los pasos de un proceso o algoritmo mediante símbolos y flechas. Se utilizan para explicar de forma clara y ordenada cómo funciona un procedimiento, permitiendo comprender cada paso desde el inicio hasta el final.

Para hacer un diagrama de flujo primero se identifica el proceso que se quiere representar. Luego se organizan los pasos en orden lógico y se utilizan símbolos específicos, como el óvalo para indicar el inicio o fin, el rectángulo para los procesos, el rombo para las decisiones y las flechas para mostrar la dirección del flujo. Finalmente, todos los elementos se conectan para formar una secuencia que explique el proceso completo.

Los diagramas de flujo se usan en diferentes áreas como la programación, la informática, la ingeniería, la administración y la educación. Sirven para planificar procesos, resolver problemas, explicar algoritmos y mejorar la comprensión de procedimientos complejos de una manera visual y sencilla.
</p>

<div class="card">

<p>
<img src="diagrama.png" alt="Ejemplo de diagrama de flujo" width="400">
</p>

</div>

<button onclick="mensaje()">Mostrar mensaje</button>

</section>

<section id="concepto">

<h2>¿Qué es un diagrama de flujo?</h2>

<p>
Un diagrama de flujo es una representación gráfica que muestra los pasos de un proceso o algoritmo utilizando símbolos y flechas. Sirve para explicar de forma visual cómo se realiza una actividad, desde el inicio hasta el final, siguiendo un orden lógico.
En un diagrama de flujo se usan diferentes símbolos para representar cada parte del proceso. Por ejemplo, el óvalo indica el inicio o el fin, el rectángulo representa una acción o proceso, el rombo se utiliza para tomar decisiones y las flechas muestran la dirección que sigue el procedimiento.
Los diagramas de flujo se utilizan en áreas como la programación, la informática, la ingeniería, la administración y la educación, ya que ayudan a comprender mejor los procesos, organizar ideas y resolver problemas de manera clara y ordenada
</p>

<div class="card">

<p>
Los diagramas de flujo se utilizan para representar procesos o algoritmos mostrando cada paso de forma ordenada mediante símbolos y flechas. Cada símbolo indica una acción, decisión o inicio y fin del proceso, permitiendo entender fácilmente cómo funciona el procedimiento.  
</p>

</div>

</section>

<section id="partes">

<h2>Partes del diagrama de flujo</h2>

<ul>

<li>Inicio / Fin</li>

<li>Proceso</li>

<li>Decisión</li>

<li>Entrada y salida</li>

<li>Conectores</li>

</ul>

<div class="card">

<p>

</p>

</div>

</section>

<section id="diagrama">

<h2>Diagrama de Flujo Interactivo</h2>

<p>
Haz clic en cada paso para ver su explicación.
</p>

<div class="diagram">

<div class="box" onclick="explicar('inicio')">Inicio</div>

<div class="box" onclick="explicar('proceso')">Proceso</div>

<div class="box" onclick="explicar('decision')">Decisión</div>

<div class="box" onclick="explicar('resultado')">Resultado</div>

<div class="box" onclick="explicar('fin')">Fin</div>

</div>

<p id="explicacion"></p>

</section>

<section id="actividad">

<h2>Actividad Interactiva</h2>

<div class="quiz">

<p>1. ¿Qué símbolo representa el inicio?</p>

<input id="r1" type="text">

<p>2. ¿Para qué sirve un diagrama de flujo?</p>

<input id="r2" type="text">

<p>3. ¿Qué representa el rombo en un diagrama?</p>

<input id="r3" type="text">

<br><br>

<button onclick="revisar()">Revisar respuestas</button>

<p id="resultado"></p>

</div>

</section>

<footer>

<p>Proyecto escolar sobre diagramas de flujo</p>

</footer>

<script>

/* MENSAJE */

function mensaje(){

alert("Bienvenido a la página interactiva de diagramas de flujo");

}

/* EXPLICACION DIAGRAMA */

function explicar(paso){

let texto="";

if(paso=="inicio"){
texto="Aquí comienza el algoritmo.";
}

if(paso=="proceso"){
texto="Aquí se realiza una acción o cálculo.";
}

if(paso=="decision"){
texto="Aquí se toma una decisión que puede cambiar el flujo.";
}

if(paso=="resultado"){
texto="Aquí se muestra el resultado.";
}

if(paso=="fin"){
texto="Aquí termina el algoritmo.";
}

document.getElementById("explicacion").innerText=texto;

}

/* ACTIVIDAD */

function revisar(){

let r1=document.getElementById("r1").value;
let r2=document.getElementById("r2").value;
let r3=document.getElementById("r3").value;

let mensaje="Respuestas enviadas correctamente.";

if(r1=="" || r2=="" || r3==""){
mensaje="Debes responder todas las preguntas.";
}

document.getElementById("resultado").innerText=mensaje;

}

</script>

</body>

</html> 
