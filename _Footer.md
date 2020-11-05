1- Como USUÁRIO, eu quero inserir meu CPF e senha informada pela hotelaria para realizar o meu primeiro login na aplicação.
 
Teste de Aceitação:
DADO que existe um usuário cadastrado na aplicação com o CPF e a senha (que será informada pela hotelaria) ;
QUANDO o usuário inserir o CPF e a senha dada pela hotelaria;
ENTÃO o login será realizado com sucesso
 
2- Como USUÁRIO, eu quero selecionar uma data para buscar informações sobre eventos e seus horários para me manter informado.
 
Teste de Aceitação:
DADO  que tenha uma aba de pesquisa por data de eventos e seus horários;
QUANDO o usuário selecionar uma data desejada;
ENTÃO a aplicação irá mostrar uma lista de eventos e seus horários da data selecionada.
 
3- Como USUÁRIO, eu quero clicar em um evento e ver maiores detalhes dele para conhecer melhor ele.
 
Teste de Aceitação:
	DADO que cada evento possui informações cadastradas que podem ser obtidas clicando nele;
QUANDO o usuário clicar no evento;
ENTÃO a aplicação irá exibir todas as informações do evento.
 
 
4- Como USUÁRIO, eu quero ter a opção de alterar a senha informada pela hotelaria para poder ter mais segurança na minha conta.
 
Teste de Aceitação:
DADO que a aplicação permite trocar a senha informada e tenha a opção de “alterar a minha senha” ou similar;
QUANDO o usuário inserir uma nova senha e clicar em “alterar senha”;
ENTÃO a aplicação irá alterar no cadastro a senha do usuário.
	
 
5- Como USUÁRIO, eu quero ter acesso a informações de redes sociais e contato da hotelaria para que eu possa me manter atualizado das novidades da hotelaria.
 
Teste de Aceitação:
DADO que as informações das redes sociais e contatos estejam inseridas na menu da aplicação;
QUANDO o usuário clicar em “Contatos” ou algo similar;
ENTÃO irá aparecer na tela as informações de redes sociais, email e outras formas de contato.
 
 
6- Como USUÁRIO, eu quero poder filtrar qual tipo de refeição eu quero que a aplicação liste para que eu possa ver apenas aquilo que me interessa no momento.
 
Teste de Aceitação:
DADO que exista um banco de dados para armazenar as refeições;
QUANDO o usuário clicar em “Exibir Refeições”;
ENTÃO será exibido uma lista com todas as refeições e os campos para que o usuário filtre sua busca.
 
 
 
7- Como USUÁRIO, eu quero poder selecionar minha refeição desejada para poder, em breve, realizar o pedido.
 
Teste de Aceitação:
	DADO que existe a página onde todas as refeições podem ser listadas;
	QUANDO o usuário seleciona uma refeição;
	ENTÃO a refeição é enviada para a lista de pedidos.
 
 
8- Como USUÁRIO, eu quero poder adicionar mais de uma refeição, para que, quando for necessário, eu possa solicitar mais de uma refeição.
 
Teste de Aceitação:
	DADO que é possível que o usuário selecione mais de uma refeição na lista de refeições;
	QUANDO o usuário seleciona uma refeição;
	ENTÃO a refeição é adicionada e o usuário se mantém na página para selecionar mais refeições.
 
 
9- Como USUÁRIO, eu quero poder selecionar qual(s) bebidas eu quero na refeição, para poder, em breve, realizar o pedido.
 
Teste de Aceitação:
	DADO que existe um registro de todas as bebidas;
	QUANDO o usuário finaliza a escolha de refeições;
	ENTÃO são exibidas as opções de bebidas a serem selecionadas.
 
 
10- Como USUÁRIO, eu quero poder realizar a solicitação da refeição para que eu possa receber em meu quarto a refeição solicitada.
 
Teste de Aceitação:
DADO que existe a opção de receber a refeição no quarto;
QUANDO o usuário finalizar a escolha de refeição + acompanhamento;
ENTÃO ele deverá escolher a forma de recebimento e retirada da refeição.
 
 
 
11- Como USUÁRIO, eu quero poder cancelar um pedido de refeição para que eu possa ter a opção de desistir da solicitação.
 
Teste de Aceitação:
DADO que existe a opção de cancelar pedido de refeição
QUANDO o usuário escolher por essa opção
ENTÃO a solicitação do pedido será cancelada
 
 
 
12- Como USUÁRIO, eu quero poder editar um pedido de refeição para que eu possa adicionar/retirar itens na refeição.
 
Teste de Aceitação:
DADO que existe a opção de editar pedido
QUANDO o usuário escolher por essa opção
ENTÃO ele poderá editar o seu pedido
 
 
 
13- Como USUÁRIO, eu quero poder ver meus pedidos de solicitação para que eu possa ter controle do que estou pedindo.
 
Teste de Aceitação:
DADO que existe a opção de exibir lista de pedidos
QUANDO o usuário escolher por essa opção
ENTÃO deverá ser exibido a lista de pedidos que o usuário fez
 
 
 
14- Como ADMINISTRADOR, eu quero poder ver os pedidos de refeição para que eu possa informar a cozinha.
 
Teste de Aceitação:
DADO que existe um usuário administrador e uma opção de visualizar lista de pedidos de refeição
QUANDO esse usuário escolher por essa opção
ENTÃO deve ser exibido para ele todos os pedidos de refeição realizados
 
 
 
15- Como ADMINISTRADOR, eu quero poder ver os dados do solicitando do pedido para que eu possa realizar a entrega em seu quarto e/ou ligar para o quarto a fim de tirar alguma dúvida.
 
Teste de Aceitação:
DADO que existe um usuário administrador e uma opção de visualizar dados do solicitando
QUANDO esse usuário escolher por essa opção
ENTÃO deverá ser exibido para ele os dados do solicitando escolhido
 
 
 
