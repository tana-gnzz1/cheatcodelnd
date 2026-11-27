<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modelos de Examen LND</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <!-- ========================================== -->
    <!--              EXAMEN TIPO 01                -->
    <!-- ========================================== -->
    <section class="seccion-examen">
        <h2 class="titulo">Ejercicio 1 (Tipo 1)</h2>
        <div class="grid-base t1-ej1">
            <article class="caja caja-dinamica">
                <h3>Tareas para Halloween</h3>
                <ul>
                    <li>Ir de fiesta</li>
                    <li>Divertirse mucho</li>
                    <li>No pasar miedo</li>
                    <li>Hacer una pagina web de Halloween</li>
                    <li>Reirse al leer la tarea anterior</li>
                </ul>
            </article>
            <article class="caja caja-dinamica">
                <h3>Tareas para los Finaos</h3>
                <ol>
                    <li>Ir al cementerio</li>
                    <li>Vivir momentos entrañables</li>
                    <li>Acordarse de los seres queridos</li>
                    <li>Comer dulces</li>
                    <li>Ser feliz</li>
                </ol>
            </article>
        </div>
    </section>

    <section class="seccion-examen">
        <h2 class="titulo">Ejercicio 2 (Tipo 1)</h2>
        <div class="grid-base t1-ej2">
            <article class="caja">
                <h3>Primera caja</h3>
                <p>Este es el texto de la primera caja.</p>
            </article>
            <article class="caja">
                <h3>Segunda caja</h3>
                <p>Este es el texto de la segunda caja.</p>
            </article>
            <img class="foto t1-foto" src="https://picsum.photos/id/1040/800/600" alt="Ciudad">
        </div>
    </section>

    <hr>

    <!-- ========================================== -->
    <!--              EXAMEN TIPO 02                -->
    <!-- ========================================== -->
    <section class="seccion-examen">
        <h2 class="titulo">Exercise 1 - Learning Paths (Tipo 2)</h2>
        <div class="grid-base t2-ej1">
            <article class="caja caja-dinamica">
                <h3>Web Development</h3>
                <ul>
                    <li>HTML</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ul>
            </article>
            <article class="caja caja-dinamica">
                <h3>Programming</h3>
                <ol>
                    <li>Python</li>
                    <li>Java</li>
                    <li>PHP</li>
                </ol>
            </article>
            <article class="caja caja-dinamica">
                <h3>Databases</h3>
                <ul>
                    <li>SQL</li>
                    <li>Tables</li>
                    <li>Queries</li>
                </ul>
            </article>
            <article class="caja caja-dinamica t2-cyber">
                <h3>Cybersecurity</h3>
                <ol>
                    <li>Passwords</li>
                    <li>Networks</li>
                    <li>Backups</li>
                </ol>
            </article>
        </div>
    </section>

    <section class="seccion-examen">
        <h2 class="titulo">Exercise 2 - City Guide (Tipo 2)</h2>
        <div class="grid-base t2-ej2">
            <article class="caja">
                <h3>Discover</h3>
                <p>Explore interesting streets and landmarks.</p>
            </article>
            <article class="caja">
                <h3>Activities</h3>
                <p>Find places to visit and things to do.</p>
            </article>
            <article class="caja">
                <h3>Food</h3>
                <p>Try traditional dishes and local cafes.</p>
            </article>
            <img class="foto t2-foto" src="https://picsum.photos/id/1031/800/600" alt="Calle">
        </div>
    </section>

    <hr>

    <!-- ========================================== -->
    <!--              EXAMEN TIPO 03                -->
    <!-- ========================================== -->
    <section class="seccion-examen">
        <h2 class="titulo">Ejercicio 1 - Music Festival (Tipo 3)</h2>
        <div class="grid-base t3-ej1">
            <article class="caja caja-dinamica t3-concerts">
                <h3>Concerts</h3>
                <ul>
                    <li>Friday night</li>
                    <li>Saturday night</li>
                    <li>Sunday afternoon</li>
                </ul>
            </article>
            <article class="caja caja-dinamica">
                <h3>Artists</h3>
                <ol>
                    <li>The Echoes</li>
                    <li>Blue Moon</li>
                    <li>North Star</li>
                </ol>
            </article>
            <article class="caja caja-dinamica t3-tickets">
                <h3>Tickets</h3>
                <p>Book your festival pass online.</p>
            </article>
        </div>
    </section>

    <section class="seccion-examen">
        <h2 class="titulo">Nature Explorer (Tipo 3)</h2>
        <div class="grid-base t3-ej2">
            <img class="foto t3-foto" src="https://picsum.photos/id/1015/800/600" alt="Naturaleza">
            <article class="caja">
                <h3>Mountains</h3>
                <p>Discover scenic hiking routes.</p>
            </article>
            <article class="caja">
                <h3>Forests</h3>
                <p>Enjoy peaceful woodland walks.</p>
            </article>
            <article class="caja">
                <h3>Lakes</h3>
                <p>Relax by the water.</p>
            </article>
        </div>
    </section>

</body>
</html>
........................................................................................................
/* =====================================================
   RESOLUCIÓN DEL EXAMEN (MÓVIL POR DEFECTO)
   ===================================================== */
.seccion-examen {
    padding: 2rem 0;
    background-color: white;
    color: black;
    font-family: Georgia, serif;
}

.seccion-examen .titulo {
    text-align: center;
    margin-bottom: 1.5rem;
    color: black;
}

.seccion-examen ul {
    list-style-type: disc;
    padding-left: 1.5rem;
    margin: 0.5rem 0;
}

.seccion-examen ol {
    list-style-type: decimal;
    padding-left: 1.5rem;
    margin: 0.5rem 0;
}

.grid-base {
    display: grid;
    gap: 20px;
    margin: 0 2rem;
}

.caja {
    background-color: lightblue;
    padding: 1.2rem;
    text-align: left;
    color: black;
}

/* Color en Móvil para los Ejercicios 1 */
.caja-dinamica {
    background-color: lightgreen;
}

.foto {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

/* Distribución en Móvil */
.t1-ej1 { grid-template-columns: repeat(2, 1fr); }<!-- doscolumnas-->
.t1-ej2 { grid-template-columns: 1fr; } <!-- unna  columnas-->
.t2-ej1 { grid-template-columns: 1fr; }  <!-- una columnas-->
.t2-ej2 { grid-template-columns: 1fr; } <!-- una columnas-->
.t3-ej1 { grid-template-columns: 1fr; } <!-- una columnas-->
.t3-ej2 { grid-template-columns: 1fr; }<!-- una columnas-->

/* =====================================================
   EXAMEN - TABLET (768px)
   ===================================================== */
@media (min-width: 768px) {
    .caja-dinamica { background-color: lightcoral; }

    /* Tipo 1 */
    .t1-ej2 { grid-template-columns: repeat(2, 1fr); } <!-- dos cajas arriba-->
    .t1-foto { grid-column: 1 / -1; }  <!-- foto abajo ,  ocupa todo el ancho-->

    /* Tipo 2 */
    .t2-ej1 { grid-template-columns: repeat(2, 1fr); } <!-- 2x2-->
    .t2-ej2 { grid-template-columns: repeat(3, 1fr); }  <!-- 3 cajas en fila-->
    .t2-foto { grid-column: 1 / -1; }     <!-- foto abajo ,  ocupa todo el ancho-->

    /* Tipo 3 */
    .t3-ej1 { grid-template-columns: repeat(2, 1fr); }
    .t3-concerts { grid-column: 1 / -1; }  <!-- foto arria ,  ocupa todo el ancho-->
    .t3-ej2 { grid-template-columns: repeat(3, 1fr); }
    .t3-foto { grid-column: 1 / -1; }
}

/* =====================================================
   EXAMEN - ESCRITORIO (1024px)
   ===================================================== */
@media (min-width: 1024px) {
    .caja-dinamica { background-color: lightblue; }

    /* Tipo 1 */
    .t1-ej2 { grid-template-columns: repeat(3, 1fr); } 
    .t1-foto { grid-column: auto; }

    /* Tipo 2 */
    .t2-ej1 { grid-template-columns: repeat(3, 1fr); }
    .t2-cyber { grid-column: 1 / -1; }
    .t2-ej2 { grid-template-columns: repeat(2, 1fr); }
    .t2-foto { grid-column: auto; }

    /* Tipo 3 */
    .t3-concerts { grid-column: auto; }
    .t3-tickets { grid-column: 1 / -1; }
    .t3-ej2 { grid-template-columns: repeat(2, 1fr); }
    .t3-foto {
        grid-column: auto;
        grid-row: span 3;
    }
}


