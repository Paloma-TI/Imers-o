##### **HTML:**



<!DOCTYPE html>

<html lang="pt-br">

<head>

&nbsp;   <meta charset="UTF-8">

&nbsp;   <meta name="viewport" content="width=device-width, initial-scale=1.0">

&nbsp;   <title>Imersão - Transformação em Foco</title>

&nbsp;   <link rel="stylesheet" href="styles.css">

</head>

<body>



&nbsp;   <section class="hero-section">

&nbsp;       <div class="overlay"></div>

&nbsp;       <div class="hero-content">

&nbsp;           <h1>Domine o \[TEMA DA IMERSÃO]</h1>

&nbsp;           <p>Aprenda o método prático para alcançar \[OBJETIVO PRINCIPAL].</p>

&nbsp;       </div>

&nbsp;   </section>



&nbsp;   <section id="capture">

&nbsp;       <h2>Garanta sua vaga na lista de espera</h2>

&nbsp;       

&nbsp;       <form id="meuFormulario">

&nbsp;           <input type="text" name="Nome" placeholder="Seu nome completo" required>

&nbsp;           <input type="email" name="Email" placeholder="Seu melhor e-mail" required>

&nbsp;           <input type="tel" name="WhatsApp" placeholder="Seu WhatsApp" required>

&nbsp;           <button type="submit">QUERO ME INSCREVER</button>

&nbsp;       </form>



&nbsp;       <div id="mensagem-sucesso" style="display: none; text-align: center; padding: 20px;">

&nbsp;           <h2 style="color: #27ae60;">Inscrição realizada com sucesso!</h2>

&nbsp;           <p>Confira seu WhatsApp para mais detalhes em breve.</p>

&nbsp;       </div>

&nbsp;   </section>



&nbsp;   <script>

&nbsp;       const formulario = document.getElementById('meuFormulario');

&nbsp;       const mensagem = document.getElementById('mensagem-sucesso');



&nbsp;       formulario.addEventListener('submit', function(e) {

&nbsp;           e.preventDefault(); // Impede a página de recarregar

&nbsp;           

&nbsp;           // Oculta o formulário e mostra a mensagem

&nbsp;           formulario.style.display = 'none';

&nbsp;           mensagem.style.display = 'block';

&nbsp;       });

&nbsp;   </script>



</body>

</html>

