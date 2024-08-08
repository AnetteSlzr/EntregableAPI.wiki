<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página de Bebidas</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f7f7f7;
        }
        header {
            background-color: #922512;
            color: white;
            padding: 10px 0;
            text-align: center;
        }
        .container {
            width: 50%;
            margin: auto;
            overflow: hidden;
        }
        .drink {
            background-color: white;
            margin: 20px 0;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        .drink img {
            width: 100%;
            border-radius: 5px;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px 0;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>
    <header>
        <h1>Página de Bebidas</h1>
    </header>
    <div class="container">
        <section>
            <h2>Bebidas Populares</h2>
            <div class="drink">
                <h3>Mojito</h3>
                <img src="mojito.jpg" alt="Mojito">
                <p>El mojito es un cóctel tradicional cubano. Los ingredientes básicos son ron, azúcar (tradicionalmente azúcar de caña), limón, menta o hierbabuena y agua con gas.</p>
            </div>
            <div class="drink">
                <h3>Piña Colada</h3>
                <img src="pina_colada.jpg" alt="Piña Colada">
                <p>La piña colada es un cóctel originario de Puerto Rico hecho con ron, crema de coco o leche de coco y jugo de piña.</p>
            </div>
            <div class="drink">
                <h3>Margarita</h3>
                <img src="margarita.jpg" alt="Margarita">
                <p>La margarita es un cóctel mexicano preparado a base de tequila, triple seco y jugo de lima o limón.</p>
            </div>
        </section>
    </div>