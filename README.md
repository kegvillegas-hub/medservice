[Uploading forms_perfil_empresário_220126.html…]()
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Perfil Empresarial - Descubra seu Brinde Exclusivo</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #0f172a;
            color: #f8fafc;
            line-height: 1.6;
            padding: 20px;
            min-height: 100vh;
            background-image: radial-gradient(circle at 50% 50%, rgba(30, 41, 59, 0.8) 0%, rgba(15, 23, 42, 1) 100%);
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background-color: rgba(30, 41, 59, 0.8);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            overflow: hidden;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        header {
            background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%);
            color: white;
            padding: 40px 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" preserveAspectRatio="none"><path d="M0,0 L100,0 L100,100 Z" fill="rgba(255,255,255,0.1)"/></svg>');
            background-size: cover;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 15px;
            position: relative;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }
        
        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            font-weight: 300;
            max-width: 700px;
            margin: 0 auto;
            position: relative;
        }
        
        .highlight {
            color: #fbbf24;
            font-weight: 600;
        }
        
        .progress-container {
            padding: 20px 30px;
            background-color: rgba(15, 23, 42, 0.7);
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .progress-bar {
            height: 10px;
            background-color: rgba(71, 85, 105, 0.5);
            border-radius: 5px;
            flex-grow: 1;
            margin: 0 20px;
            overflow: hidden;
            position: relative;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #3b82f6 0%, #60a5fa 100%);
            width: 0%;
            border-radius: 5px;
            transition: width 0.7s ease;
            position: relative;
            overflow: hidden;
        }
        
        .progress-fill::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            bottom: 0;
            right: 0;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            animation: shimmer 2s infinite;
        }
        
        @keyframes shimmer {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }
        
        .progress-text {
            font-weight: 600;
            color: #60a5fa;
            white-space: nowrap;
            font-size: 1.1rem;
        }
        
        .form-container {
            padding: 40px 30px;
        }
        
        .question-section {
            display: none;
            animation: fadeIn 0.5s ease;
        }
        
        .question-section.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .section-header {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
        }
        
        .section-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(135deg, #3b82f6 0%, #1e40af 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            font-size: 1.3rem;
        }
        
        .section-title {
            font-size: 1.8rem;
            color: #fbbf24;
            margin-bottom: 5px;
        }
        
        .question-number {
            display: inline-block;
            background-color: #3b82f6;
            color: white;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            text-align: center;
            line-height: 36px;
            margin-right: 12px;
            font-weight: bold;
            font-size: 1.1rem;
        }
        
        h2 {
            display: inline-block;
            font-size: 1.6rem;
            color: #f1f5f9;
            margin-bottom: 25px;
        }
        
        .question-text {
            font-size: 1.2rem;
            margin-bottom: 30px;
            color: #cbd5e1;
            line-height: 1.8;
        }
        
        .options-container {
            display: grid;
            grid-template-columns: 1fr;
            gap: 15px;
            margin-bottom: 40px;
        }
        
        @media (min-width: 768px) {
            .options-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        .option {
            padding: 22px 20px;
            border: 2px solid #475569;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            position: relative;
            background-color: rgba(30, 41, 59, 0.7);
        }
        
        .option:hover {
            border-color: #60a5fa;
            background-color: rgba(30, 41, 59, 0.9);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .option.selected {
            border-color: #fbbf24;
            background-color: rgba(59, 130, 246, 0.15);
            box-shadow: 0 5px 15px rgba(251, 191, 36, 0.2);
        }
        
        .option input[type="radio"], 
        .option input[type="checkbox"] {
            margin-right: 15px;
            transform: scale(1.3);
            accent-color: #3b82f6;
        }
        
        .option label {
            cursor: pointer;
            flex-grow: 1;
            font-weight: 500;
            font-size: 1.1rem;
        }
        
        .input-text {
            width: 100%;
            padding: 18px 20px;
            border: 2px solid #475569;
            border-radius: 12px;
            background-color: rgba(30, 41, 59, 0.7);
            color: #f1f5f9;
            font-size: 1.1rem;
            transition: all 0.3s ease;
        }
        
        .input-text:focus {
            outline: none;
            border-color: #3b82f6;
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
        }
        
        .buttons-container {
            display: flex;
            justify-content: space-between;
            margin-top: 40px;
        }
        
        .btn {
            padding: 16px 32px;
            border: none;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            min-width: 150px;
        }
        
        .btn i {
            margin-right: 8px;
        }
        
        .btn-prev {
            background-color: rgba(71, 85, 105, 0.5);
            color: #cbd5e1;
        }
        
        .btn-prev:hover:not(:disabled) {
            background-color: rgba(71, 85, 105, 0.8);
            transform: translateY(-2px);
        }
        
        .btn-next {
            background: linear-gradient(135deg, #3b82f6 0%, #1e40af 100%);
            color: white;
        }
        
        .btn-next:hover {
            background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(59, 130, 246, 0.4);
        }
        
        .btn-submit {
            background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
            color: white;
        }
        
        .btn-submit:hover {
            background: linear-gradient(135deg, #d97706 0%, #f59e0b 100%);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(245, 158, 11, 0.4);
        }
        
        .result-container {
            padding: 50px 30px;
            text-align: center;
            display: none;
        }
        
        .result-container.active {
            display: block;
            animation: fadeIn 0.8s ease;
        }
        
        .result-header {
            margin-bottom: 40px;
        }
        
        .result-icon {
            font-size: 5rem;
            color: #3b82f6;
            margin-bottom: 20px;
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        
        .result-title {
            font-size: 2.5rem;
            color: #fbbf24;
            margin-bottom: 15px;
        }
        
        .result-subtitle {
            font-size: 1.3rem;
            color: #cbd5e1;
            margin-bottom: 40px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .profile-box {
            background: linear-gradient(135deg, rgba(30, 41, 59, 0.8) 0%, rgba(15, 23, 42, 0.8) 100%);
            border-radius: 20px;
            padding: 30px;
            margin-bottom: 40px;
            border: 1px solid rgba(251, 191, 36, 0.3);
            text-align: left;
        }
        
        .profile-title {
            color: #fbbf24;
            font-size: 1.8rem;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .profile-description {
            color: #e2e8f0;
            font-size: 1.2rem;
            line-height: 1.8;
        }
        
        .reveal-container {
            margin-top: 50px;
            padding: 30px;
            background: rgba(15, 23, 42, 0.7);
            border-radius: 20px;
            border: 1px solid rgba(59, 130, 246, 0.3);
        }
        
        .reveal-title {
            color: #60a5fa;
            font-size: 1.8rem;
            margin-bottom: 20px;
        }
        
        .reveal-text {
            color: #cbd5e1;
            font-size: 1.2rem;
            margin-bottom: 30px;
        }
        
        .roulette-container {
            position: relative;
            height: 200px;
            margin: 40px auto;
            max-width: 600px;
            overflow: hidden;
            border-radius: 15px;
            background: rgba(30, 41, 59, 0.5);
            border: 2px solid rgba(59, 130, 246, 0.3);
        }
        
        .roulette-wheel {
            display: flex;
            position: absolute;
            left: 0;
            transition: transform 4s cubic-bezier(0.2, 0.8, 0.3, 1);
        }
        
        .roulette-item {
            width: 200px;
            height: 200px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: rgba(15, 23, 42, 0.8);
            border-right: 1px solid rgba(59, 130, 246, 0.3);
            color: #cbd5e1;
            font-weight: 600;
            font-size: 1.1rem;
        }
        
        .roulette-item i {
            font-size: 3rem;
            margin-bottom: 15px;
            color: #3b82f6;
        }
        
        .roulette-pointer {
            position: absolute;
            top: 50%;
            right: 30px;
            transform: translateY(-50%);
            color: #fbbf24;
            font-size: 3rem;
            z-index: 10;
            text-shadow: 0 0 10px rgba(251, 191, 36, 0.7);
        }
        
        .brinde-reveal {
            display: none;
            margin-top: 40px;
            padding: 30px;
            background: linear-gradient(135deg, rgba(30, 41, 59, 0.9) 0%, rgba(15, 23, 42, 0.9) 100%);
            border-radius: 20px;
            border: 2px solid rgba(251, 191, 36, 0.5);
            animation: fadeIn 1s ease;
        }
        
        .brinde-reveal.active {
            display: block;
        }
        
        .brinde-icon {
            font-size: 4rem;
            color: #fbbf24;
            margin-bottom: 20px;
        }
        
        .brinde-title {
            color: #fbbf24;
            font-size: 2.2rem;
            margin-bottom: 15px;
        }
        
        .brinde-description {
            color: #e2e8f0;
            font-size: 1.3rem;
            margin-bottom: 25px;
            line-height: 1.7;
        }
        
        .brinde-code {
            display: inline-block;
            background: rgba(15, 23, 42, 0.8);
            padding: 15px 30px;
            border-radius: 10px;
            font-size: 1.8rem;
            letter-spacing: 3px;
            color: #fbbf24;
            border: 1px dashed #fbbf24;
            margin-top: 20px;
            font-family: monospace;
        }
        
        .btn-restart {
            background: linear-gradient(135deg, #10b981 0%, #059669 100%);
            color: white;
            margin: 30px auto;
            display: block;
        }
        
        .btn-restart:hover {
            background: linear-gradient(135deg, #059669 0%, #10b981 100%);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(16, 185, 129, 0.4);
        }
        
        footer {
            text-align: center;
            margin-top: 40px;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #94a3b8;
            font-size: 0.95rem;
        }
        
        .loading {
            display: none;
            text-align: center;
            padding: 40px;
        }
        
        .loading.active {
            display: block;
        }
        
        .spinner {
            width: 70px;
            height: 70px;
            border: 6px solid rgba(59, 130, 246, 0.3);
            border-top: 6px solid #3b82f6;
            border-radius: 50%;
            animation: spin 1.2s linear infinite;
            margin: 0 auto 30px;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .loading-text {
            font-size: 1.3rem;
            color: #cbd5e1;
            animation: pulse 2s infinite;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Perfil Empresarial</h1>
            <p class="subtitle">Descubra seu <span class="highlight">perfil único</span> e aguarde a revelação do seu <span class="highlight">brinde exclusivo</span></p>
        </header>
        
        <div class="progress-container">
            <span class="progress-text">Progresso</span>
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
            <span class="progress-text" id="progressText">1/12</span>
        </div>
        
        <div class="form-container">
            <!-- Pergunta 1 -->
            <div class="question-section active" id="question1">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-user"></i>
                    </div>
                    <div>
                        <div class="section-title">Dados Básicos</div>
                        <div><span class="question-number">1</span><h2>Nome completo</h2></div>
                    </div>
                </div>
                <p class="question-text">Para personalizarmos sua experiência, por favor, informe seu nome completo:</p>
                <input type="text" class="input-text" id="nome" placeholder="Digite seu nome completo">
                <div class="buttons-container">
                    <button class="btn btn-prev" disabled><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 2 -->
            <div class="question-section" id="question2">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-building"></i>
                    </div>
                    <div>
                        <div class="section-title">Dados Básicos</div>
                        <div><span class="question-number">2</span><h2>Empresa (ramo de atuação)</h2></div>
                    </div>
                </div>
                <p class="question-text">Em qual ramo sua empresa atua?</p>
                <input type="text" class="input-text" id="empresa" placeholder="Ex: Tecnologia, Consultoria, Varejo...">
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 3 -->
            <div class="question-section" id="question3">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-heartbeat"></i>
                    </div>
                    <div>
                        <div class="section-title">Estilo de Vida e Interesses</div>
                        <div><span class="question-number">3</span><h2>Recarga de energias</h2></div>
                    </div>
                </div>
                <p class="question-text">Como você costuma recarregar as energias após um dia intenso de trabalho?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="energia1" name="energia" value="Praticando esportes/exercícios">
                        <label for="energia1">Praticando esportes/exercícios</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="energia2" name="energia" value="Lendo/estudando">
                        <label for="energia2">Lendo/estudando</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="energia3" name="energia" value="Assistindo séries/filmes">
                        <label for="energia3">Assistindo séries/filmes</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="energia4" name="energia" value="Encontrando amigos/família">
                        <label for="energia4">Encontrando amigos/família</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="energia5" name="energia" value="Outros">
                        <label for="energia5">Outros</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 4 -->
            <div class="question-section" id="question4">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-running"></i>
                    </div>
                    <div>
                        <div class="section-title">Estilo de Vida e Interesses</div>
                        <div><span class="question-number">4</span><h2>Esporte favorito</h2></div>
                    </div>
                </div>
                <p class="question-text">Qual seu esporte favorito? (se praticante)</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="esporte1" name="esporte" value="Futebol">
                        <label for="esporte1">Futebol</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="esporte2" name="esporte" value="Corrida/Caminhada">
                        <label for="esporte2">Corrida/Caminhada</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="esporte3" name="esporte" value="Academia/Musculação">
                        <label for="esporte3">Academia/Musculação</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="esporte4" name="esporte" value="Natação">
                        <label for="esporte4">Natação</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="esporte5" name="esporte" value="Outros">
                        <label for="esporte5">Outros</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 5 -->
            <div class="question-section" id="question5">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-mountain"></i>
                    </div>
                    <div>
                        <div class="section-title">Estilo de Vida e Interesses</div>
                        <div><span class="question-number">5</span><h2>Aventuras e experiências</h2></div>
                    </div>
                </div>
                <p class="question-text">Como você se descreveria em relação a aventuras/novas experiências?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="aventura1" name="aventura" value="Aventureiro">
                        <label for="aventura1">Aventureiro, sempre buscando algo novo</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="aventura2" name="aventura" value="Moderado">
                        <label for="aventura2">Moderado, gosto de novidades com certa segurança</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="aventura3" name="aventura" value="Tradicional">
                        <label for="aventura3">Tradicional, prefiro o conhecido e confiável</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 6 -->
            <div class="question-section" id="question6">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-wine-glass-alt"></i>
                    </div>
                    <div>
                        <div class="section-title">Preferências Pessoais</div>
                        <div><span class="question-number">6</span><h2>Bebida preferida</h2></div>
                    </div>
                </div>
                <p class="question-text">Qual tipo de bebida você mais aprecia?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="bebida1" name="bebida" value="Café (especialidades)">
                        <label for="bebida1">Café (especialidades)</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="bebida2" name="bebida" value="Chá (quais tipos)">
                        <label for="bebida2">Chá (quais tipos)</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="bebida3" name="bebida" value="Vinho (tinto/branco/espumante)">
                        <label for="bebida3">Vinho (tinto/branco/espumante)</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="bebida4" name="bebida" value="Whisky/Drinks sofisticados">
                        <label for="bebida4">Whisky/Drinks sofisticados</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="bebida5" name="bebida" value="Água/opções saudáveis">
                        <label for="bebida5">Água/opções saudáveis</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 7 -->
            <div class="question-section" id="question7">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-book"></i>
                    </div>
                    <div>
                        <div class="section-title">Preferências Pessoais</div>
                        <div><span class="question-number">7</span><h2>Leitura preferida</h2></div>
                    </div>
                </div>
                <p class="question-text">Qual seu tipo de leitura preferida?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="leitura1" name="leitura" value="Livros de negócios/gestão">
                        <label for="leitura1">Livros de negócios/gestão</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="leitura2" name="leitura" value="Biografias de sucesso">
                        <label for="leitura2">Biografias de sucesso</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="leitura3" name="leitura" value="Ficção/literatura">
                        <label for="leitura3">Ficção/literatura</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="leitura4" name="leitura" value="Revistas especializadas">
                        <label for="leitura4">Revistas especializadas</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="leitura5" name="leitura" value="Não tenho muito tempo para leitura">
                        <label for="leitura5">Não tenho muito tempo para leitura</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 8 -->
            <div class="question-section" id="question8">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <div>
                        <div class="section-title">Preferências Pessoais</div>
                        <div><span class="question-number">8</span><h2>Tecnologia valorizada</h2></div>
                    </div>
                </div>
                <p class="question-text">Que tipo de tecnologia você mais valoriza?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="tech1" name="tech" value="Dispositivos inteligentes">
                        <label for="tech1">Dispositivos inteligentes (smartwatch, etc.)</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="tech2" name="tech" value="Acessórios para produtividade">
                        <label for="tech2">Acessórios para produtividade</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="tech3" name="tech" value="Gadgets para viagem">
                        <label for="tech3">Gadgets para viagem</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="tech4" name="tech" value="Equipamentos para home office">
                        <label for="tech4">Equipamentos para home office</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="tech5" name="tech" value="Não sou muito ligado em tecnologia">
                        <label for="tech5">Não sou muito ligado em tecnologia</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 9 -->
            <div class="question-section" id="question9">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <div>
                        <div class="section-title">Estilo Profissional</div>
                        <div><span class="question-number">9</span><h2>Estilo de liderança</h2></div>
                    </div>
                </div>
                <p class="question-text">Como você descreveria seu estilo de liderança?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="lideranca1" name="lideranca" value="Visionário/inovador">
                        <label for="lideranca1">Visionário/inovador</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="lideranca2" name="lideranca" value="Pragmático/resultados">
                        <label for="lideranca2">Pragmático/resultados</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="lideranca3" name="lideranca" value="Colaborativo/participativo">
                        <label for="lideranca3">Colaborativo/participativo</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="lideranca4" name="lideranca" value="Motivador/inspirador">
                        <label for="lideranca4">Motivador/inspirador</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 10 -->
            <div class="question-section" id="question10">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-tools"></i>
                    </div>
                    <div>
                        <div class="section-title">Estilo Profissional</div>
                        <div><span class="question-number">10</span><h2>Ferramenta essencial</h2></div>
                    </div>
                </div>
                <p class="question-text">Qual ferramenta você considera mais essencial no seu dia a dia?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="ferramenta1" name="ferramenta" value="Agenda/planner físico">
                        <label for="ferramenta1">Agenda/planner físico</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="ferramenta2" name="ferramenta" value="Aplicativos de produtividade">
                        <label for="ferramenta2">Aplicativos de produtividade</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="ferramenta3" name="ferramenta" value="Caneta/Bloco de notas">
                        <label for="ferramenta3">Caneta/Bloco de notas</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="ferramenta4" name="ferramenta" value="Headphone para reuniões">
                        <label for="ferramenta4">Headphone para reuniões</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="ferramenta5" name="ferramenta" value="Outros">
                        <label for="ferramenta5">Outros</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 11 -->
            <div class="question-section" id="question11">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-plane"></i>
                    </div>
                    <div>
                        <div class="section-title">Viagem e Lazer</div>
                        <div><span class="question-number">11</span><h2>Viagem de lazer preferida</h2></div>
                    </div>
                </div>
                <p class="question-text">Qual seu tipo de viagem de lazer preferida?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="viagem1" name="viagem" value="Praia/descanso">
                        <label for="viagem1">Praia/descanso</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="viagem2" name="viagem" value="Montanha/aventura">
                        <label for="viagem2">Montanha/aventura</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="viagem3" name="viagem" value="Cultural/histórica">
                        <label for="viagem3">Cultural/histórica</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="viagem4" name="viagem" value="Urbana (grandes cidades)">
                        <label for="viagem4">Urbana (grandes cidades)</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="viagem5" name="viagem" value="Cruzeiro/luxo">
                        <label for="viagem5">Cruzeiro/luxo</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-next" onclick="nextQuestion()">Próxima <i class="fas fa-arrow-right"></i></button>
                </div>
            </div>
            
            <!-- Pergunta 12 -->
            <div class="question-section" id="question12">
                <div class="section-header">
                    <div class="section-icon">
                        <i class="fas fa-handshake"></i>
                    </div>
                    <div>
                        <div class="section-title">Valores Pessoais</div>
                        <div><span class="question-number">12</span><h2>Valor em parceiros de negócios</h2></div>
                    </div>
                </div>
                <p class="question-text">O que mais valoriza em um parceiro de negócios?</p>
                <div class="options-container">
                    <div class="option">
                        <input type="radio" id="valor1" name="valor" value="Confiabilidade">
                        <label for="valor1">Confiabilidade</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="valor2" name="valor" value="Inovação">
                        <label for="valor2">Inovação</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="valor3" name="valor" value="Agilidade">
                        <label for="valor3">Agilidade</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="valor4" name="valor" value="Qualidade">
                        <label for="valor4">Qualidade</label>
                    </div>
                    <div class="option">
                        <input type="radio" id="valor5" name="valor" value="Preço competitivo">
                        <label for="valor5">Preço competitivo</label>
                    </div>
                </div>
                <div class="buttons-container">
                    <button class="btn btn-prev" onclick="prevQuestion()"><i class="fas fa-arrow-left"></i> Anterior</button>
                    <button class="btn btn-submit" onclick="submitForm()">Ver meu perfil e brinde <i class="fas fa-gift"></i></button>
                </div>
            </div>
            
            <!-- Tela de processamento -->
            <div class="loading" id="loading">
                <div class="spinner"></div>
                <p class="loading-text">Analisando suas respostas e preparando seu perfil exclusivo...</p>
            </div>
            
            <!-- Resultado -->
            <div class="result-container" id="result">
                <div class="result-header">
                    <div class="result-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <h1 class="result-title">Seu Perfil Empresarial</h1>
                    <p class="result-subtitle">Com base em suas respostas, identificamos seu perfil único de empreendedor</p>
                </div>
                
                <div class="profile-box">
                    <h2 class="profile-title" id="profileTitle">Perfil Analisado</h2>
                    <p class="profile-description" id="profileDescription"></p>
                </div>
                
                <div class="reveal-container" id="revealContainer">
                    <h2 class="reveal-title">Agora é hora de revelar seu brinde exclusivo!</h2>
                    <p class="reveal-text">Com base no seu perfil, selecionamos um presente especial para você. Clique no botão abaixo para girar a roleta e descobrir seu brinde.</p>
                    
                    <div class="roulette-container" id="rouletteContainer">
                        <div class="roulette-wheel" id="rouletteWheel">
                            <!-- Itens da roleta serão adicionados via JavaScript -->
                        </div>
                        <div class="roulette-pointer">
                            <i class="fas fa-caret-right"></i>
                        </div>
                    </div>
                    
                    <button class="btn btn-submit" id="spinButton" onclick="spinRoulette()">
                        <i class="fas fa-redo-alt"></i> Girar a Roleta do Brinde
                    </button>
                    
                    <div class="brinde-reveal" id="brindeReveal">
                        <div class="brinde-icon">
                            <i class="fas fa-gift"></i>
                        </div>
                        <h2 class="brinde-title" id="brindeTitle">Brinde Revelado!</h2>
                        <p class="brinde-description" id="brindeDescription"></p>
                        <p class="brinde-description">Para resgatar seu brinde, apresente este código:</p>
                        <div class="brinde-code" id="brindeCode">XXXX-XXXX</div>
                        <button class="btn btn-restart" onclick="restartForm()"><i class="fas fa-sync-alt"></i> Refazer Teste</button>
                    </div>
                </div>
            </div>
        </div>
        
        <footer>
            <p>© 2023 Perfil Empresarial | Este formulário coleta informações para personalizar sua experiência e oferecer brindes exclusivos.</p>
        </footer>
    </div>

    <script>
        // Configuração inicial
        let currentQuestion = 1;
        const totalQuestions = 12;
        const userAnswers = {};
        
        // Brindes disponíveis
        const brindes = [
            {
                nome: "Consultoria de Novidades e Tendências da China",
                descricao: "Uma sessão exclusiva de consultoria com nossos especialistas em mercado chinês, revelando as últimas tendências e oportunidades de negócio.",
                icone: "fas fa-globe-asia"
            },
            {
                nome: "Kit de Amostras Exclusivas",
                descricao: "Um kit premium com amostras de produtos inovadores selecionados especialmente para o seu perfil empresarial.",
                icone: "fas fa-box-open"
            },
            {
                nome: "Vinho/Whisky Exclusivo",
                descricao: "Uma garrafa exclusiva de vinho ou whisky selecionado, perfeito para celebrar conquistas ou momentos especiais.",
                icone: "fas fa-wine-bottle"
            },
            {
                nome: "Livro 'Importação da China'",
                descricao: "Edição especial do livro 'Importação da China' com insights valiosos e estratégias para expandir seus negócios.",
                icone: "fas fa-book"
            },
            {
                nome: "Chamada com Influenciador (10min)",
                descricao: "Uma conversa exclusiva de 10 minutos com um influenciador do seu setor para networking e insights valiosos.",
                icone: "fas fa-user-check"
            },
            {
                nome: "Ingresso para Evento Exclusivo",
                descricao: "Um ingresso VIP para nosso próximo evento exclusivo, com networking de alto nível e palestras inspiradoras.",
                icone: "fas fa-ticket-alt"
            }
        ];
        
        // Inicializar progresso
        updateProgress();
        
        // Adicionar interatividade às opções
        document.querySelectorAll('.option').forEach(option => {
            option.addEventListener('click', function() {
                const input = this.querySelector('input');
                
                // Para ambos radios e checkboxes
                if (input.type === 'radio' || input.type === 'checkbox') {
                    // Desmarcar todos do mesmo grupo (para radios)
                    if (input.type === 'radio') {
                        document.querySelectorAll(`input[name="${input.name}"]`).forEach(radio => {
                            radio.parentElement.classList.remove('selected');
                        });
                    }
                    
                    // Alternar estado
                    input.checked = !input.checked;
                    this.classList.toggle('selected');
                }
            });
        });
        
        // Funções de navegação
        function nextQuestion() {
            // Validar se a pergunta atual foi respondida
            if (!validateCurrentQuestion()) {
                alert('Por favor, responda a pergunta antes de continuar.');
                return;
            }
            
            // Salvar resposta atual
            saveCurrentAnswer();
            
            // Esconder pergunta atual
            document.getElementById(`question${currentQuestion}`).classList.remove('active');
            
            // Mostrar próxima pergunta
            currentQuestion++;
            document.getElementById(`question${currentQuestion}`).classList.add('active');
            
            // Atualizar progresso
            updateProgress();
        }
        
        function prevQuestion() {
            // Esconder pergunta atual
            document.getElementById(`question${currentQuestion}`).classList.remove('active');
            
            // Mostrar pergunta anterior
            currentQuestion--;
            document.getElementById(`question${currentQuestion}`).classList.add('active');
            
            // Atualizar progresso
            updateProgress();
        }
        
        function validateCurrentQuestion() {
            const currentSection = document.getElementById(`question${currentQuestion}`);
            
            if (currentQuestion === 1 || currentQuestion === 2) {
                // Perguntas de texto
                const input = currentSection.querySelector('.input-text');
                return input.value.trim() !== '';
            } else {
                // Perguntas de escolha (radio)
                const selectedRadio = currentSection.querySelector('input[type="radio"]:checked');
                return selectedRadio !== null;
            }
        }
        
        function saveCurrentAnswer() {
            const currentSection = document.getElementById(`question${currentQuestion}`);
            
            switch(currentQuestion) {
                case 1:
                    userAnswers.nome = currentSection.querySelector('#nome').value;
                    break;
                case 2:
                    userAnswers.empresa = currentSection.querySelector('#empresa').value;
                    break;
                case 3:
                    const energia = currentSection.querySelector('input[name="energia"]:checked');
                    if (energia) userAnswers.energia = energia.value;
                    break;
                case 4:
                    const esporte = currentSection.querySelector('input[name="esporte"]:checked');
                    if (esporte) userAnswers.esporte = esporte.value;
                    break;
                case 5:
                    const aventura = currentSection.querySelector('input[name="aventura"]:checked');
                    if (aventura) userAnswers.aventura = aventura.value;
                    break;
                case 6:
                    const bebida = currentSection.querySelector('input[name="bebida"]:checked');
                    if (bebida) userAnswers.bebida = bebida.value;
                    break;
                case 7:
                    const leitura = currentSection.querySelector('input[name="leitura"]:checked');
                    if (leitura) userAnswers.leitura = leitura.value;
                    break;
                case 8:
                    const tech = currentSection.querySelector('input[name="tech"]:checked');
                    if (tech) userAnswers.tech = tech.value;
                    break;
                case 9:
                    const lideranca = currentSection.querySelector('input[name="lideranca"]:checked');
                    if (lideranca) userAnswers.lideranca = lideranca.value;
                    break;
                case 10:
                    const ferramenta = currentSection.querySelector('input[name="ferramenta"]:checked');
                    if (ferramenta) userAnswers.ferramenta = ferramenta.value;
                    break;
                case 11:
                    const viagem = currentSection.querySelector('input[name="viagem"]:checked');
                    if (viagem) userAnswers.viagem = viagem.value;
                    break;
                case 12:
                    const valor = currentSection.querySelector('input[name="valor"]:checked');
                    if (valor) userAnswers.valor = valor.value;
                    break;
            }
        }
        
        function updateProgress() {
            const progressFill = document.getElementById('progressFill');
            const progressText = document.getElementById('progressText');
            
            const progressPercentage = (currentQuestion / totalQuestions) * 100;
            progressFill.style.width = `${progressPercentage}%`;
            progressText.textContent = `${currentQuestion}/${totalQuestions}`;
            
            // Atualizar estado dos botões
            const prevButton = document.querySelector('.btn-prev');
            if (currentQuestion === 1) {
                prevButton.disabled = true;
            } else {
                prevButton.disabled = false;
            }
        }
        
        function submitForm() {
            // Validar última pergunta
            if (!validateCurrentQuestion()) {
                alert('Por favor, responda a pergunta antes de ver seu resultado.');
                return;
            }
            
            // Salvar última resposta
            saveCurrentAnswer();
            
            // Esconder última pergunta
            document.getElementById(`question${currentQuestion}`).classList.remove('active');
            
            // Mostrar tela de carregamento
            document.getElementById('loading').classList.add('active');
            
            // Simular processamento
            setTimeout(function() {
                document.getElementById('loading').classList.remove('active');
                document.getElementById('result').classList.add('active');
                
                // Atualizar progresso para 100%
                document.getElementById('progressFill').style.width = '100%';
                document.getElementById('progressText').textContent = 'Completo!';
                
                // Gerar resultado personalizado
                generateResult();
                
                // Inicializar roleta
                initRoulette();
            }, 2500);
        }
        
        function generateResult() {
            // Determinar perfil com base nas respostas
            let profileTitle = "";
            let profileDescription = "";
            
            // Analisar respostas para determinar o perfil
            const nome = userAnswers.nome || "Empreendedor";
            const empresa = userAnswers.empresa || "seu setor";
            
            // Lógica de determinação do perfil (simplificada para exemplo)
            if (userAnswers.lideranca === "Visionário/inovador" && userAnswers.aventura === "Aventureiro") {
                profileTitle = "Visionário Inovador";
                profileDescription = `${nome}, você é um verdadeiro visionário no mundo dos negócios. Sua capacidade de enxergar oportunidades onde outros veem desafios, combinada com sua mente inovadora, faz de você um líder à frente do seu tempo no ramo de ${empresa}. Você não tem medo de explorar o novo e sua abordagem ousada inspira todos ao seu redor.`;
            } else if (userAnswers.lideranca === "Pragmático/resultados" && userAnswers.valor === "Confiabilidade") {
                profileTitle = "Estrategista Confiável";
                profileDescription = `${nome}, seu perfil é de um estrategista sólido e confiável. No ramo de ${empresa}, você valoriza resultados concretos e relações duradouras. Sua abordagem pragmática e foco na execução fazem de você um parceiro de negócios valioso e um líder que entrega consistentemente.`;
            } else if (userAnswers.lideranca === "Colaborativo/participativo" && userAnswers.energia === "Encontrando amigos/família") {
                profileTitle = "Líder Conector";
                profileDescription = `${nome}, você é um líder que entende o poder das conexões humanas. No setor de ${empresa}, sua habilidade em construir relações sólidas e trabalhar em equipe é sua maior força. Você valoriza o crescimento coletivo e sabe que os melhores resultados vêm da colaboração e do respeito mútuo.`;
            } else if (userAnswers.lideranca === "Motivador/inspirador" && userAnswers.leitura === "Biografias de sucesso") {
                profileTitle = "Inspirador Motivacional";
                profileDescription = `${nome}, você possui a rara habilidade de inspirar e motivar pessoas. No ramo de ${empresa}, sua energia contagiosa e visão positiva são catalisadores para o crescimento e inovação. Você acredita no potencial das pessoas e sabe como extrair o melhor de cada membro da sua equipe.`;
            } else {
                // Perfil padrão baseado em outras combinações
                profileTitle = "Empreendedor Multifacetado";
                profileDescription = `${nome}, você é um profissional versátil que combina diferentes habilidades e abordagens no setor de ${empresa}. Sua capacidade de adaptação e visão ampla permitem que você navegue por diferentes cenários com maestria. Você valoriza tanto a inovação quanto a execução sólida, tornando-se um ativo valioso em qualquer equipe ou projeto.`;
            }
            
            // Adicionar detalhes baseados em outras respostas
            if (userAnswers.esporte) {
                profileDescription += ` Sua preferência por ${userAnswers.esporte.toLowerCase()} revela uma busca por equilíbrio entre mente e corpo.`;
            }
            
            if (userAnswers.bebida) {
                profileDescription += ` Seu gosto por ${userAnswers.bebida.toLowerCase()} refina seu paladar para experiências únicas.`;
            }
            
            if (userAnswers.viagem) {
                profileDescription += ` Sua preferência por viagens do tipo ${userAnswers.viagem.toLowerCase()} mostra que você busca experiências que complementam sua vida profissional.`;
            }
            
            // Atualizar elementos na página
            document.getElementById('profileTitle').textContent = profileTitle;
            document.getElementById('profileDescription').textContent = profileDescription;
        }
        
        function initRoulette() {
            const rouletteWheel = document.getElementById('rouletteWheel');
            rouletteWheel.innerHTML = '';
            
            // Duplicar os brindes para criar uma roleta contínua
            const duplicatedBrindes = [...brindes, ...brindes, ...brindes];
            
            // Criar itens da roleta
            duplicatedBrindes.forEach((brinde, index) => {
                const item = document.createElement('div');
                item.className = 'roulette-item';
                item.innerHTML = `
                    <i class="${brinde.icone}"></i>
                    <span>${brinde.nome}</span>
                `;
                rouletteWheel.appendChild(item);
            });
            
            // Definir largura da roleta baseada no número de itens
            const itemWidth = 200;
            rouletteWheel.style.width = `${duplicatedBrindes.length * itemWidth}px`;
        }
        
        function spinRoulette() {
            const spinButton = document.getElementById('spinButton');
            spinButton.disabled = true;
            spinButton.innerHTML = '<i class="fas fa-spinner fa-spin"></i> Girando...';
            
            const rouletteWheel = document.getElementById('rouletteWheel');
            const itemWidth = 200;
            
            // Calcular posição final aleatória
            const minSpin = 5; // Mínimo de voltas completas
            const maxSpin = 8; // Máximo de voltas completas
            const spins = minSpin + Math.random() * (maxSpin - minSpin);
            const randomOffset = Math.floor(Math.random() * brindes.length);
            
            // Posição final (em pixels)
            const finalPosition = -(spins * brindes.length * itemWidth + randomOffset * itemWidth);
            
            // Posição inicial
            rouletteWheel.style.transform = 'translateX(0)';
            
            // Animar a roleta
            setTimeout(() => {
                rouletteWheel.style.transform = `translateX(${finalPosition}px)`;
            }, 10);
            
            // Após a animação, revelar o brinde
            setTimeout(() => {
                // Selecionar brinde aleatório
                const brindeIndex = randomOffset;
                const brindeSelecionado = brindes[brindeIndex];
                
                // Gerar código aleatório
                const code = generateRandomCode();
                
                // Atualizar elementos do brinde
                document.getElementById('brindeTitle').textContent = brindeSelecionado.nome;
                document.getElementById('brindeDescription').textContent = brindeSelecionado.descricao;
                document.getElementById('brindeCode').textContent = code;
                
                // Mostrar revelação do brinde
                document.getElementById('brindeReveal').classList.add('active');
                
                // Rolar para a revelação
                document.getElementById('brindeReveal').scrollIntoView({ behavior: 'smooth' });
            }, 4100);
        }
        
        function generateRandomCode() {
            const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ0123456789';
            let code = '';
            for (let i = 0; i < 8; i++) {
                if (i === 4) code += '-';
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return code;
        }
        
        function restartForm() {
            // Resetar variáveis
            currentQuestion = 1;
            
            // Limpar respostas
            for (let key in userAnswers) {
                delete userAnswers[key];
            }
            
            // Resetar formulário
            document.querySelectorAll('input[type="text"]').forEach(input => {
                input.value = '';
            });
            
            document.querySelectorAll('input[type="radio"], input[type="checkbox"]').forEach(input => {
                input.checked = false;
                input.parentElement.classList.remove('selected');
            });
            
            // Esconder resultado
            document.getElementById('result').classList.remove('active');
            document.getElementById('brindeReveal').classList.remove('active');
            
            // Mostrar primeira pergunta
            document.getElementById('question1').classList.add('active');
            
            // Resetar progresso
            updateProgress();
            
            // Rolar para o topo
            window.scrollTo(0, 0);
        }
        
        // Inicializar roleta quando a página carregar
        window.addEventListener('DOMContentLoaded', function() {
            initRoulette();
        });
    </script>
</body>
</html>
