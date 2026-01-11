
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Loja do Jailson | Roblox</title>
    <style>
        /* Estilos Gerais */
        body { font-family: 'Segoe UI', sans-serif; background: #000; color: #fff; text-align: center; padding: 20px; margin: 0; padding-bottom: 80px; }
        .container { max-width: 500px; margin: auto; }
        
        /* Imagens dos Itens */
        .foto-item { 
            width: 100%; 
            height: 180px; 
            object-fit: cover; 
            border-radius: 10px; 
            margin-bottom: 10px;
            background: #222;
        }

        /* Cards de Itens */
        .item { background: #111; border: 2px solid #f68802; border-radius: 15px; padding: 15px; margin-bottom: 20px; transition: 0.3s; }
        .item:hover { transform: translateY(-5px); box-shadow: 0 5px 15px rgba(246, 136, 2, 0.4); }
        
        /* Botões */
        .btn { background: #f68802; color: #fff; padding: 15px; text-decoration: none; display: block; border-radius: 10px; font-weight: bold; margin-top: 10px; }
        .btn:active { background: #d67602; }
        
        /* Seção Como Comprar */
        .passo-a-passo { background: #1a1a1a; padding: 20px; border-radius: 15px; text-align: left; margin-top: 30px; border-left: 5px solid #f68802; }
        .passo-a-passo h2 { color: #f68802; margin-top: 0; font-size: 1.2rem; }
        .passo-a-passo ol { padding-left: 20px; color: #ccc; }
        .passo-a-passo li { margin-bottom: 10px; }

        /* Botão Flutuante */
        .wpp-float { 
            position: fixed; width: 60px; height: 60px; bottom: 20px; right: 20px; 
            background-color: #25d366; color: #FFF; border-radius: 50px; text-align: center; 
            font-size: 30px; box-shadow: 2px 2px 3px #999; z-index: 100;
            display: flex; align-items: center; justify-content: center; text-decoration: none;
        }

        h1 { color: #f68802; text-shadow: 2px 2px #000; }
        .preco { color: #00e676; font-size: 1.3rem; font-weight: bold; }
    </style>
</head>
<body>

    <div class="container">
        <h1>🛒 LOJA ROBLOX DO JAILSON</h1>
        <p>Itens exclusivos com entrega imediata!</p>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+ESPAGUETE" alt="Espaguete" class="foto-item">
            <h3>Espaguete Tualetti</h3>
            <p class="preco">R$ 100,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+o+Espaguete+Tualetti" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+LA+JOLLY" alt="La Jolly" class="foto-item">
            <h3>La Jolly Grande</h3>
            <p class="preco">R$ 80,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+o+La+Jolly+Grande" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+LOS+67" alt="Los 67" class="foto-item">
            <h3>Los 67</h3>
            <p class="preco">R$ 30,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+o+Los+67" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+LOS+MOBILES" alt="Los Mobiles" class="foto-item">
            <h3>Los Mobiles</h3>
            <p class="preco">R$ 15,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+o+Los+Mobiles" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+LOS+COMB" alt="Los Comb" class="foto-item">
            <h3>Los Comb</h3>
            <p class="preco">R$ 7,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+o+Los+Comb" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+LOS+GRANDE" alt="Los Grande" class="foto-item">
            <h3>Los Grande</h3>
            <p class="preco">R$ 7,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+o+Los+Grande" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="item">
            <img src="https://via.placeholder.com/400x200/111/f68802?text=FOTO+NOETEIRA" alt="Noeteira" class="foto-item">
            <h3>Noeteira</h3>
            <p class="preco">R$ 5,00</p>
            <a href="https://wa.me/5567991755438?text=Quero+a+Noeteira" class="btn">COMPRAR AGORA</a>
        </div>

        <div class="passo-a-passo">
            <h2>COMO COMPRAR? ✅</h2>
            <ol>
                <li>Escolha o item e clique em <b>COMPRAR AGORA</b>.</li>
                <li>Mande a mensagem automática no meu WhatsApp.</li>
                <li>Realize o pagamento via Pix ou Cartão.</li>
                <li>Eu entrego seu item dentro do jogo imediatamente!</li>
            </ol>
        </div>
    </div>

    <a href="https://wa.me/5567991755438?text=Dúvida" class="wpp-float" target="_blank">
        <span style="font-size: 10px; font-weight: bold;">SUPORTE</span>
    </a>

</body>
</html>
