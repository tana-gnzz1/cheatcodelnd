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

/* ========================================== */
/*      ESTILOS COMUNES A TODOS LOS MODELOS   */
/* ========================================== */
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Georgia, serif;
}

.seccion-examen {
    margin-bottom: 3rem;
}

.titulo {
    text-align: center;
}

.grid-base {
    display: grid;
    gap: 20px;         /* Requisito fijo: gap de 20px */
    margin: 0 2rem;    /* Requisito fijo: margen lateral de 2rem */
}

.caja {
    background-color: lightblue; /* Color celeste por defecto (Escritorio) */
    padding: 1.2rem;
    text-align: left;
}

.foto {
    width: 100%;
    height: 100%;
    object-fit: cover; /* Evita que la foto se deforme */
    display: block;
}

/* ========================================== */
/*         ESCRITORIO (Por defecto)           */
/* ========================================== */

/* --- TIPO 1 --- */
.t1-ej1 { grid-template-columns: repeat(2, 1fr); } /* 2 columnas */
.t1-ej2 { grid-template-columns: repeat(3, 1fr); } /* 2 cajas + foto en fila */

/* --- TIPO 2 --- */
.t2-ej1 { grid-template-columns: repeat(3, 1fr); } /* 3 arriba */
.t2-cyber { grid-column: 1 / -1; }                 /* Cybersecurity ocupa toda la fila de abajo */
.t2-ej2 { grid-template-columns: repeat(2, 1fr); } /* 2x2 (Discover/Activities arriba, Food/Foto abajo) */

/* --- TIPO 3 --- */
.t3-ej1 { grid-template-columns: repeat(2, 1fr); } /* 2 arriba */
.t3-tickets { grid-column: 1 / -1; }               /* Tickets ocupa toda la fila de abajo */
.t3-ej2 { grid-template-columns: repeat(2, 1fr); } /* 2 columnas: Foto izquierda, 3 cajas derecha */
.t3-foto { grid-row: span 3; }                     /* La foto se estira para igualar la altura de las 3 cajas */


/* ========================================== */
/*           TABLET (hasta 1024px)            */
/* ========================================== */
@media (max-width: 1024px) {
    /* Cambio de color a rojo/colorado en todos los Ejercicios 1 */
    .caja-dinamica {
        background-color: lightcoral;
    }

    /* --- TIPO 1 --- */
    /* t1-ej1 no cambia de columnas (sigue en 2) */
    .t1-ej2 { grid-template-columns: repeat(2, 1fr); } /* 2 cajas arriba */
    .t1-foto { grid-column: 1 / -1; }                  /* Foto ocupa todo el ancho abajo */

    /* --- TIPO 2 --- */
    .t2-ej1 { grid-template-columns: repeat(2, 1fr); } /* Pasa a 2x2 */
    .t2-cyber { grid-column: auto; }                   /* Quitamos el ancho completo */
    .t2-ej2 { grid-template-columns: repeat(3, 1fr); } /* 3 cajas arriba */
    .t2-foto { grid-column: 1 / -1; }                  /* Foto ocupa todo el ancho abajo */

    /* --- TIPO 3 --- */
    .t3-concerts { grid-column: 1 / -1; }              /* Concerts pasa a ocupar todo el ancho arriba */
    .t3-tickets { grid-column: auto; }                 /* Tickets vuelve a ocupar 1 columna al lado de Artists */
    .t3-ej2 { grid-template-columns: repeat(3, 1fr); } /* 3 cajas abajo */
    .t3-foto { 
        grid-row: auto;                                /* Quitamos el estirado vertical */
        grid-column: 1 / -1;                           /* Foto ocupa todo el ancho arriba */
    }
}


/* ========================================== */
/*            MÓVIL (hasta 600px)             */
/* ========================================== */
@media (max-width: 600px) {
    /* Cambio de color a verde en todos los Ejercicios 1 */
    .caja-dinamica {
        background-color: lightgreen;
    }

    /* --- TIPO 1 --- */
    /* OJO: En Tipo 1 Ej 1 siguen siendo 2 columnas en móvil, así que no tocamos .t1-ej1 */
    .t1-ej2 { grid-template-columns: 1fr; }

    /* --- TIPO 2 --- */
    .t2-ej1 { grid-template-columns: 1fr; }
    .t2-ej2 { grid-template-columns: 1fr; }

    /* --- TIPO 3 --- */
    .t3-ej1 { grid-template-columns: 1fr; }
    .t3-ej2 { grid-template-columns: 1fr; }
}
