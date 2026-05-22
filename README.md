<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <meta property="og:title" content="Universo da Luz">
    <meta property="og:description" content="Clique para falar conosco no WhatsApp, ver nosso endereço e horários de atendimento.">
    <meta property="og:image" content="https://i.postimg.cc/zG4Bx4Nk/unnamed.jpg">
    <meta property="og:image:type" content="image/jpeg">
    <meta property="og:image:width" content="300">
    <meta property="og:image:height" content="300">
    <meta property="og:type" content="website">
    
    <title>Universo da Luz - Cartão Digital</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Montserrat', sans-serif; }

        body {
            background: linear-gradient(135deg, #e0f2fe 0%, #bae6fd 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.5);
            border-radius: 30px;
            width: 100%;
            max-width: 380px;
            padding: 40px 25px;
            text-align: center;
            box-shadow: 0 25px 50px rgba(14, 165, 233, 0.1);
            transition: all 0.3s ease;
        }

        .card:hover { transform: translateY(-5px); box-shadow: 0 30px 60px rgba(14, 165, 233, 0.15); }

        .profile-pic-container {
            width: 110px;
            height: 110px;
            border-radius: 50%;
            margin: 0 auto 25px;
            padding: 5px;
            background: white;
            box-shadow: 0 10px 25px rgba(14, 165, 233, 0.2);
            position: relative;
        }

        .profile-pic-container::after {
            content: '';
            position: absolute;
            top: -5px; left: -5px; right: -5px; bottom: -5px;
            border-radius: 50%;
            border: 2px solid #bae6fd;
        }

        .profile-pic {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            object-fit: cover;
            display: block;
        }

        h1 { font-size: 26px; color: #0f172a; font-weight: 700; margin-bottom: 8px; letter-spacing: -0.5px; }
        .slogan { font-size: 15px; color: #475569; margin-bottom: 35px; font-weight: 300; }

        .btn-whatsapp {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            width: 100%;
            padding: 18px;
            background-color: #25D366;
            color: white;
            text-decoration: none;
            font-size: 17px;
            font-weight: 600;
            border-radius: 50px;
            box-shadow: 0 10px 25px rgba(37, 211, 102, 0.3);
            transition: all 0.3s ease;
            margin-bottom: 25px;
        }

        .btn-whatsapp:hover {
            background-color: #20ba5a;
            box-shadow: 0 15px 30px rgba(37, 211, 102, 0.4);
            transform: scale(1.02);
        }

        .btn-whatsapp i { font-size: 24px; }

        .info-links { display: flex; flex-direction: column; gap: 12px; text-align: left; }

        .info-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px 20px;
            background: #f0f9ff;
            border: 1px solid #e0f2fe;
            border-radius: 15px;
            text-decoration: none;
            color: #334155;
            transition: all 0.2s ease;
        }

        .info-item:hover {
            background: #e0f2fe;
            border-color: #bae6fd;
            transform: translateX(3px);
        }

        .info-item i { color: #0ea5e9; font-size: 20px; width: 25px; text-align: center; }
        .info-content h2 { font-size: 13px; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; color: #0369a1; margin-bottom: 2px; }
        .info-content p { font-size: 14px; font-weight: 400; line-height: 1.4; }
        .footer { margin-top: 40px; font-size: 11px; color: #94a3b8; text-transform: uppercase; letter-spacing: 2px; }
    </style>
</head>
<body>

    <div class="card">
        
        <div class="profile-pic-container">
            <img src="https://i.postimg.cc/zG4Bx4Nk/unnamed.jpg" alt="Logo Universo da Luz" class="profile-pic">
        </div>

        <h1>Universo da Luz</h1>
        <p class="slogan">Iluminando seus momentos e transformando ambientes.</p>

        <a href="https://wa.me/551121500500?text=Ol%C3%A1%21+Gostaria+de+saber+mais+sobre+os+produtos+do+Universo+da+Luz." 
           class="btn-whatsapp" 
           target="_blank">
            <i class="fa-brands fa-whatsapp"></i>
            Conversar no WhatsApp
        </a>

        <div class="info-links">
            <a href="https://www.google.com/maps/search/?api=1&query=Avenida+Oratorio+2829+Sao+Paulo" class="info-item" target="_blank">
                <i class="fa-solid fa-map-location-dot"></i>
                <div class="info-content">
                    <h2>Nossa Loja Física</h2>
                    <p>Avenida Oratório, 2829 - SP</p>
                </div>
            </a>

            <div class="info-item">
                <i class="fa-solid fa-clock"></i>
                <div class="info-content">
                    <h2>Horário de Atendimento</h2>
                    <p>Seg. a Sáb: 09:00 às 17:20</p>
                </div>
            </div>
        </div>

        <div class="footer">
            Atendimento Digital
        </div>
    </div>

</body>
</html>
