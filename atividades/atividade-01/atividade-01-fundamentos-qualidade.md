# Atividade 1: Fundamentos e Características da Qualidade no LocalEats

**Unidade Curricular:** Qualidade de Software
**Projeto:** LocalEats
**Equipe:** Julio de Almeida Caldas

---

## Tarefa 1: Fundamentos da qualidade

| Tipo | Necessidade | Interessado | Consequência se não for atendida |
|---|---|---|---|
| Explícita | O usuário deve poder pesquisar e filtrar restaurantes por especialidade ou localização. | Usuário | Não encontra o restaurante desejado, perde tempo e abandona a aplicação. |
| Explícita | O usuário deve poder fazer um pedido e consultá-lo depois. | Usuário e restaurante | O usuário não consegue comprar ou acompanhar o que pediu; o restaurante perde vendas. |
| Implícita | Os dados da conta (e-mail, senha) e os pedidos devem ser protegidos, e cada usuário só deve acessar as suas próprias informações. | Usuário e negócio (LocalEats) | Vazamento ou acesso indevido a dados, perda de confiança e possíveis problemas legais (LGPD). |
| Implícita | A aplicação deve responder em tempo aceitável e ser fácil de usar, inclusive no celular, com mensagens de erro claras. | Usuário | O usuário se frustra, comete erros ao pedir ou desiste de usar o sistema. |

**Um sistema que implementa todas as funcionalidades solicitadas pode ter baixa qualidade?**

Sim. Qualidade é atender necessidades explícitas e implícitas, e não apenas ter as funcionalidades. O LocalEats pode permitir "criar conta" e "fazer pedido" e, ainda assim, armazenar senhas sem proteção ou deixar um usuário ver pedidos de outro, o que fere a necessidade implícita de segurança dos dados. Ele também pode ser tão lento ou confuso no celular que ninguém consiga concluir um pedido. Nesses casos a funcionalidade existe, mas o sistema não é adequado ao uso real.

---

## Tarefa 2: Exploração da aplicação

| Integrante | Funcionalidade | O que foi realizado | O que foi observado | Evidência |
|---|---|---|---|---|
| Individual | Entrar no sistema | Uso esperado: [completar: login com conta de teste válida]. Uso alternativo: informei o e-mail julin@teste.com com senha incorreta e, em outra tentativa, um e-mail sem "@" (novojuli.com). | Com a senha incorreta, o acesso não foi concedido e apareceu a mensagem "Invalid credentials", em inglês. Com o e-mail sem "@", o navegador exibiu o aviso "Inclua um "@" no endereço de e-mail" e destacou o campo; a mensagem "Invalid credentials" da tentativa anterior continuou visível na tela. | [julio-login-senha-invalida.png](evidencias/julio-login-senha-invalida.png), [julio-login-email-sem-arroba.png](evidencias/julio-login-email-sem-arroba.png) |
| Individual | Criar conta | Uso esperado: [completar: cadastro com dados fictícios novos]. Uso alternativo: na aba "Criar Conta", informei nome "lol", e-mail teste@teste.com (já utilizado) e uma senha de 4 caracteres, e cliquei em "Registrar". | A tela exibiu a mensagem "Email already registered", em inglês, e o campo de e-mail ficou com borda vermelha. | [julio-criar-conta-email-ja-registrado.png](evidencias/julio-criar-conta-email-ja-registrado.png) |
| Individual | Pesquisar restaurantes | Uso esperado: com o filtro "Todos" selecionado, pesquisei "Zona Sul". Uso alternativo: pesquisei "Japonesa" no mesmo campo. | A busca "Zona Sul" listou Restaurante Sabor 0 (Italiana), Sabor 2 (Japonesa) e Sabor 5 (Brasileira), todos em Zona Sul. A busca "Japonesa" exibiu "Nenhum restaurante encontrado.", embora outras telas mostrem restaurantes classificados como Japonesa (Sabor 1 e Sabor 2). | [julio-busca-zona-sul.png](evidencias/julio-busca-zona-sul.png), [julio-busca-japonesa-sem-resultado.png](evidencias/julio-busca-japonesa-sem-resultado.png) |
| Individual | Fazer pedido | Uso esperado: abri o Restaurante Sabor 1 e adicionei "Prato Especial 1" ao pedido. Uso alternativo: [completar: tentar finalizar sem itens, se testado]. Depois abri "Meus Pedidos". | O painel "Seu Pedido" mostrou "1 itens", "1x Prato Especial 1" por R$ 38.17 e total de R$ 38.17, com o botão "Finalizar Pedido". Em "Meus Pedidos", a tela "Histórico de Transações" listou o Pedido #360 com status "PENDING", "Restaurante ID: 1" e "1x Item Id #1", no valor de R$ 59.17. | [julio-pedido-carrinho.png](evidencias/julio-pedido-carrinho.png), [julio-meus-pedidos.png](evidencias/julio-meus-pedidos.png) |

---

## Tarefa 3: Requisitos e características de qualidade

| Integrante | Requisito de qualidade | Característica ou subcaracterística (ISO/IEC 25010) | Justificativa | Como avaliar |
|---|---|---|---|---|
| Individual | (Entrar) O sistema deve conceder acesso somente com e-mail e senha corretos e, em caso de falha, negar o acesso sem revelar qual dos dois dados está errado. | Segurança: autenticidade | No LocalEats, o login protege os pedidos e os favoritos de cada usuário. Na exploração, a senha incorreta foi negada com uma mensagem genérica ("Invalid credentials"), comportamento que evita informar a um invasor se o e-mail existe. A autenticidade é a subcaracterística predominante, pois trata de confirmar a identidade de quem acessa. | Tentar entrar com senha errada, com e-mail inexistente e com dados corretos, comparando se o acesso é negado e se a mensagem de falha é a mesma nos dois primeiros casos. |
| Individual | (Criar conta) Ao preencher o cadastro com dados inválidos ou já utilizados, o sistema deve explicar o problema em português claro, indicando o campo a corrigir. | Usabilidade: proteção contra erros do usuário | Na exploração, o cadastro com e-mail repetido foi barrado, mas a mensagem "Email already registered" apareceu em inglês, o que pode dificultar o entendimento de usuários brasileiros. A característica trata de ajudar o usuário a evitar e corrigir erros, que é o foco do requisito. | Enviar cadastros com e-mail repetido, e-mail inválido e campos vazios, e contar quantas mensagens estão em português e indicam qual campo corrigir. |
| Individual | (Pesquisar) Pesquisar por uma especialidade oferecida nos filtros deve retornar todos os restaurantes cadastrados dessa especialidade. | Adequação funcional: completude funcional | A busca é a principal forma de achar restaurantes no LocalEats. Na exploração, "Zona Sul" retornou restaurantes, mas "Japonesa" retornou "Nenhum restaurante encontrado", embora existam restaurantes Japonesa na aplicação. Isso mostra um resultado incompleto para uma necessidade declarada. | Para cada especialidade (Italiana, Japonesa, Brasileira, Mexicana), comparar o resultado da busca por texto com o resultado do filtro correspondente e com a lista de restaurantes de "Todos". |
| Individual | (Fazer pedido) A tela de pedido e o histórico devem identificar o restaurante e os itens pelo nome, e não por números de identificação. | Usabilidade: reconhecimento de adequação | No carrinho, o item aparece como "Prato Especial 1", mas em "Meus Pedidos" aparece "Restaurante ID: 1" e "Item Id #1". O usuário precisa reconhecer o que pediu sem interpretar códigos, e essa é a característica que melhor descreve o requisito. | Pedir a algumas pessoas que, olhando o histórico, digam em qual restaurante e quais pratos foi feito um pedido, e contar quantas acertam sem ajuda. |

---

## Uso de inteligência artificial

**Ferramenta utilizada:**
Claude

**Como foi utilizada:**
Apoio para estruturar o documento e sugerir exemplos de necessidades implícitas e de características da ISO/IEC 25010.

**Como as respostas foram verificadas:**
Conferiu cada observação da Tarefa 2 com as minhas capturas de tela, mantendo apenas o que aparece nas imagens. Revisou os requisitos, as características e as justificativas da Tarefa 3 comparando com o material da disciplina e com o comportamento que observou na aplicação, e ajustou o que não correspondia.

