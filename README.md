PROJETO: APLICAÇÃO DE GESTÃO DE MATERIAL ESCOLAR

1. OBJETIVO

Desenvolver uma aplicação moderna para gerir produtos, material escolar,
requisições, stock e utilizadores.

A aplicação deverá funcionar em computadores e telemóveis, partilhando
o mesmo backend e a mesma base de dados.

2. DESIGN ORIGINAL

O design inicial foi criado no Figma Make.

Link do projeto:
https://www.figma.com/make/rCcMF0OJT43QI1Wh6TAWe4/Workout-tracker-design?t=hMGVIRjz6szoaDJC-20&fullscreen=1

IMPORTANTE:
- Preservar o design existente.
- Não começar do zero sem necessidade.
- Não eliminar páginas ou funcionalidades existentes.
- Corrigir os erros visuais e funcionais gradualmente.
- Reutilizar os componentes existentes sempre que possível.
- Manter uma cópia de segurança do projeto original.
- Não substituir o design original por uma interface completamente
  diferente.

O design deverá ser analisado antes de começar a implementação.

3. TECNOLOGIAS ESCOLHIDAS

FRONTEND:
- React para desenvolver a interface web.
- CSS para o design, animações e responsividade.

APLICAÇÃO PARA COMPUTADOR:
- Electron para criar uma aplicação instalável que reutilize a interface
  React.

APLICAÇÃO PARA TELEMÓVEL:
- React Native para desenvolver a aplicação móvel para Android e iOS.

BACKEND:
- Java como linguagem de programação.
- Spring Boot para desenvolver a API e a lógica do servidor.

BASE DE DADOS:
- PostgreSQL para guardar os dados.

COMUNICAÇÃO:
- API REST para comunicar entre as aplicações e o backend.

CONTROLO DE VERSÕES:
- Git e GitHub para guardar o código e recuperar versões anteriores.

Não utilizar Dart ou Flutter nesta arquitetura, porque a escolha atual
é utilizar React, React Native e Java.

4. SISTEMA DE SCANNER FÍSICO

A aplicação deverá permitir utilizar um leitor de códigos de barras USB,
semelhante aos utilizados nas caixas dos supermercados.

O leitor será ligado ao computador e utilizado para identificar produtos.

Preferência:
- Leitor USB com funcionamento HID, semelhante a um teclado.
- O scanner envia o código de barras para a aplicação.
- O sistema deverá suportar o envio do código seguido de Enter,
  quando essa for a configuração do leitor.

FUNCIONAMENTO:
1. O utilizador abre a área de requisição.
2. O scanner fica preparado para receber códigos.
3. O utilizador lê o código de barras de um produto.
4. A aplicação envia o código para o backend.
5. O backend procura o produto na base de dados.
6. Se o produto existir e houver disponibilidade, é adicionado ao carrinho.
7. Se o produto já estiver no carrinho, aumenta-se a quantidade.
8. A interface apresenta uma confirmação visual.
9. O scanner fica preparado para ler o próximo produto.

Se o produto não existir, apresentar uma mensagem de erro.

Se não houver stock suficiente, impedir a adição de uma quantidade
superior à permitida.

O scanner não deve depender da câmara do telemóvel, pois o método
principal de leitura será um leitor físico USB.

5. CARRINHO

Criar um carrinho semelhante ao de uma loja, mas adaptado à requisição
de material escolar.

O carrinho deverá apresentar:
- Nome do produto.
- Imagem.
- Código de barras.
- Quantidade.
- Disponibilidade.
- Opção para alterar quantidades.
- Opção para remover produtos.
- Número total de unidades.

Deverá existir um botão para confirmar a requisição.

Não assumir que os produtos são vendidos.
Não exigir pagamentos.
Não apresentar preços como informação obrigatória.

6. GESTÃO DE PRODUTOS

Cada produto deverá possuir:
- Identificador interno.
- Nome.
- Descrição.
- Categoria.
- Código de barras, quando aplicável.
- Quantidade existente.
- Quantidade disponível.
- Quantidade reservada.
- Estado do produto.

Deverá ser possível:
- Criar produtos.
- Editar produtos.
- Consultar produtos.
- Desativar produtos.
- Pesquisar por nome ou código de barras.
- Consultar o histórico de stock.

7. GESTÃO DE REQUISIÇÕES

Cada requisição deverá possuir:
- Número identificador.
- Utilizador responsável.
- Produtos requisitados.
- Quantidades.
- Data de criação.
- Estado atual.

Estados possíveis:
- Pendente.
- Em análise.
- Aprovada.
- Em preparação.
- Disponível para levantamento.
- Entregue.
- Recusada.

A aplicação deverá permitir consultar o histórico das requisições.

O stock deve ser atualizado de acordo com as regras definidas para
aprovação, reserva, entrega e devolução do material.

As operações devem ser realizadas no backend, evitando inconsistências
quando vários utilizadores tentam requisitar os mesmos produtos.

8. UTILIZADORES E PERMISSÕES

ALUNO:
- Consultar produtos.
- Adicionar produtos ao carrinho.
- Submeter requisições.
- Consultar os próprios pedidos.

PROFESSOR OU RESPONSÁVEL:
- Consultar requisições.
- Aprovar ou recusar pedidos, quando autorizado.
- Consultar a disponibilidade.

ADMINISTRADOR:
- Gerir produtos.
- Gerir utilizadores.
- Gerir stock.
- Consultar requisições.
- Consultar o histórico de operações.

As permissões devem ser verificadas no backend.

9. SEGURANÇA

- Implementar autenticação.
- Proteger as funcionalidades administrativas.
- Validar os dados recebidos.
- Não guardar palavras-passe em texto simples.
- Não expor credenciais da base de dados no frontend.
- Proteger as operações de alteração do stock.
- Garantir que os utilizadores só acedem aos dados autorizados.

10. ESTRUTURA DO PROJETO

Organizar o projeto de forma semelhante a:

WorkoutTracker/
    frontend/
        React
    mobile/
        React Native
    desktop/
        Electron
    backend/
        Java + Spring Boot
    database/
        scripts SQL e documentação
    docs/
        documentação do projeto

A estrutura definitiva poderá ser ajustada depois de analisar o código
já existente.

11. MÉTODO DE DESENVOLVIMENTO

Desenvolver o projeto por etapas.

ETAPA 1:
Analisar e preservar o design do Figma.

ETAPA 2:
Guardar cópias de segurança e preparar o repositório GitHub.

ETAPA 3:
Analisar o código gerado pelo Figma Make, se existir.

ETAPA 4:
Corrigir os erros visuais e funcionais.

ETAPA 5:
Desenvolver a interface React.

ETAPA 6:
Implementar o scanner USB e o carrinho.

ETAPA 7:
Desenvolver o backend Java com Spring Boot.

ETAPA 8:
Criar a base de dados PostgreSQL.

ETAPA 9:
Ligar o frontend à API REST.

ETAPA 10:
Implementar autenticação, permissões e gestão de stock.

ETAPA 11:
Testar as funcionalidades e corrigir erros.

ETAPA 12:
Desenvolver a versão para computador com Electron.

ETAPA 13:
Desenvolver a versão móvel com React Native.

Não tentar implementar todas as funcionalidades ao mesmo tempo.

12. REGRAS IMPORTANTES PARA CONTINUAR O PROJETO

Antes de cada alteração:
- Analisar os ficheiros existentes.
- Verificar as funcionalidades já implementadas.
- Preservar o código que funciona.
- Evitar duplicar componentes.
- Explicar as alterações realizadas.
- Testar as funcionalidades alteradas.

Nunca afirmar que uma funcionalidade está concluída sem a testar.

Se alguma informação estiver em falta, perguntar antes de assumir
decisões importantes.

PRÓXIMO PASSO:

Quando o desenvolvimento começar, verificar primeiro o estado do design
e do código guardado.

Não criar uma aplicação nova antes de verificar se é possível aproveitar
o trabalho existente.
