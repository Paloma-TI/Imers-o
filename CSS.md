#### **CSS:**



**\* {**

    **margin: 0;**

    **padding: 0;**

    **box-sizing: border-box;**

**}**



**/\* 2. Fundo Total (O "Pulo do Gato") \*/**

**body {**

    **font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;**

    **background-image: url('arte\\ .png'); /\* Verifique se o nome e pasta estão corretos \*/**

    **background-size: 100% auto; /\* Ajusta o tamanho da imagem para 80% da largura da tela \*/**

    **background-position: center 30%;**

    **background-repeat: no-repeat;**

    **background-attachment: fixed; /\* A imagem fica parada enquanto você rola \*/**

    **min-height: 100vh;**

    **display: flex;**

    **flex-direction: column;**

    **align-items: center;**

    **justify-content: center;**

    **padding: 20px;**

**}**



**/\* 3. Área de Título (Hero) \*/**

**.hero-section {**

    **color: white;**

    **text-align: center;**

    **margin-bottom: 30px;**

    **padding: 20px;**

    **text-shadow: 2px 2px 4px rgba(0,0,0,0.5); /\* Sombra no texto para melhorar a leitura \*/**

**}**



**h1 { font-size: 2.5rem; margin-bottom: 10px; }**

**p { font-size: 1.2rem; }**



**/\* 4. Caixa do Formulário (O destaque) \*/**

**#capture {** 

    **max-width: 400px;** 

    **width: 100%;**

    **background: rgba(255, 255, 255, 0.95); /\* Fundo branco levemente transparente \*/**

    **padding: 30px;** 

    **border-radius: 15px;** 

    **box-shadow: 0 10px 25px rgba(0,0,0,0.2);** 

**}**



**/\* 5. Inputs e Botões \*/**

**input {** 

    **width: 100%;** 

    **padding: 12px;** 

    **margin: 10px 0;** 

    **border: 1px solid #ddd;** 

    **border-radius: 8px;** 

    **box-sizing: border-box;** 

    **font-size: 1rem;**

**}**



**button {** 

    **width: 100%;** 

    **padding: 15px;** 

    **background: #643e1e;** 

    **color: white;** 

    **border: none;** 

    **border-radius: 8px;** 

    **font-weight: bold;** 

    **cursor: pointer;** 

    **font-size: 1rem;**

    **transition: background 0.3s;**

**}**



**button:hover { background: #d35400; }**



**/\* Mensagem de sucesso escondida \*/**

**#mensagem-sucesso {** 

    **display: none;** 

    **text-align: center;** 

    **padding: 20px;** 

**}**

