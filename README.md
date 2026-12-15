PROJETO PAP: SRGMEE
SISTEMA DE REQUISIÇÃO E GESTÃO DE MATERIAL ELETRÓNICO ESCOLAR

0. REPOSITÓRIOS DO PROJETO

O projeto está dividido em dois repositórios:

- pap- (este repositório)
  Documentação do projeto e cópia de segurança do design original
  do Figma Make (ficheiro "Workout tracker design.zip").

- PAP-Gestao-Material-Escolar
  Código da aplicação desktop SRGMEE, em C# com WPF (.NET 8).
  https://github.com/pzqcqsd7z4-del/PAP-Gestao-Material-Escolar

1. OBJETIVO

Desenvolver uma aplicação desktop para Windows que permita gerir o
material eletrónico da escola (portáteis, tablets, projetores, áudio,
etc.), o stock e as requisições feitas pelos professores.

2. DESIGN ORIGINAL

O design inicial foi criado no Figma Make.

Link do projeto:
https://www.figma.com/make/rCcMF0OJT43QI1Wh6TAWe4/Workout-tracker-design?t=hMGVIRjz6szoaDJC-20&fullscreen=1

O código exportado do Figma Make (React) está guardado neste
repositório em "Workout tracker design.zip" como cópia de segurança
e referência visual. Não é o código da aplicação final.

A aplicação WPF já reproduz a identidade visual verde e branca
deste design.

IMPORTANTE:
- Preservar o design existente.
- Não eliminar páginas ou funcionalidades existentes.
- Corrigir os erros visuais e funcionais gradualmente.
- Reutilizar os componentes existentes sempre que possível.
- Não substituir o design por uma interface completamente diferente.

3. TECNOLOGIAS ESCOLHIDAS

APLICAÇÃO:
- C# como linguagem de programação.
- WPF (.NET 8) para a interface desktop em Windows.
- Visual Studio 2022 como ambiente de desenvolvimento.

BASE DE DADOS:
- MySQL para guardar os dados.
- Ligação a partir de C# com a biblioteca MySqlConnector
  (ou Entity Framework Core com o fornecedor Pomelo para MySQL).

CONTROLO DE VERSÕES:
- Git e GitHub para guardar o código e recuperar versões anteriores.

Decisão tomada: a arquitetura anterior (React, Electron,
React Native, Java/Spring Boot e PostgreSQL) foi abandonada.
O projeto segue com C# WPF e MySQL. Não existe versão para
telemóvel nesta fase.

4. SISTEMA DE SCANNER FÍSICO

A aplicação deverá permitir utilizar um leitor de códigos de barras USB,
semelhante aos utilizados nas caixas dos supermercados.

O leitor será ligado ao computador e utilizado para identificar
equipamentos.

Preferência:
- Leitor USB com funcionamento HID, semelhante a um teclado.
- O scanner envia o código de barras para a aplicação como se fosse
  escrito no teclado.
- O sistema deverá suportar o envio do código seguido de Enter,
  quando essa for a configuração do leitor.

Na aplicação WPF, a leitura será feita num campo de texto com foco
na área de requisição: quando chega o Enter, a aplicação procura
o código na base de dados.

FUNCIONAMENTO:
1. O utilizador abre a área de requisição.
2. O scanner fica preparado para receber códigos.
3. O utilizador lê o código de barras de um equipamento.
4. A aplicação procura o equipamento na base de dados MySQL.
5. Se o equipamento existir e houver disponibilidade, é adicionado
   ao carrinho.
6. Se o equipamento já estiver no carrinho, aumenta-se a quantidade.
7. A interface apresenta uma confirmação visual.
8. O scanner fica preparado para ler o próximo código.

Se o equipamento não existir, apresentar uma mensagem de erro.

Se não houver stock suficiente, impedir a adição de uma quantidade
superior à disponível.

5. CARRINHO

Criar um carrinho semelhante ao de uma loja, mas adaptado à
requisição de material eletrónico.

O carrinho deverá apresentar:
- Nome do equipamento.
- Imagem.
- Código de barras.
- Quantidade.
- Disponibilidade.
- Opção para alterar quantidades.
- Opção para remover equipamentos.
- Número total de unidades.

Deverá existir um botão para confirmar a requisição.

Não assumir que o material é vendido.
Não exigir pagamentos.
Não apresentar preços.

6. GESTÃO DE EQUIPAMENTOS

Cada equipamento deverá possuir:
- Identificador interno (ex.: EQ-001).
- Nome.
- Descrição.
- Categoria (Portáteis, Tablets, Projetores, Áudio, ...).
- Código de barras.
- Quantidade existente.
- Quantidade disponível.
- Quantidade reservada.
- Estado (ativo ou desativado).

Deverá ser possível:
- Criar equipamentos.
- Editar equipamentos.
- Consultar equipamentos.
- Desativar equipamentos.
- Pesquisar por nome ou código de barras.
- Consultar o histórico de stock.

7. GESTÃO DE REQUISIÇÕES

Cada requisição deverá possuir:
- Número identificador (ex.: REQ-2026-0142).
- Professor responsável.
- Equipamentos requisitados.
- Quantidades.
- Finalidade e observações.
- Data de criação.
- Data prevista de devolução.
- Estado atual.

Estados possíveis:
- Pendente.
- Em análise.
- Aprovada.
- Em preparação.
- Disponível para levantamento.
- Entregue (em utilização).
- Devolvida.
- Recusada.

A aplicação deverá permitir consultar o histórico das requisições.

Regras de stock:
- Ao aprovar, as quantidades passam de disponíveis a reservadas.
- Ao entregar, as quantidades reservadas saem do stock disponível.
- Ao devolver, as quantidades voltam a ficar disponíveis.
- Ao recusar, as quantidades reservadas são libertadas.
- Cada alteração fica registada no histórico de movimentos.

As alterações de stock devem ser feitas dentro de transações MySQL,
para evitar inconsistências quando vários professores tentam
requisitar o mesmo equipamento ao mesmo tempo.

8. UTILIZADORES E PERMISSÕES

Só professores e administradores têm acesso à aplicação.
Os alunos não utilizam a aplicação.

PROFESSOR:
- Consultar o catálogo e a disponibilidade.
- Usar o scanner e o carrinho.
- Submeter requisições.
- Consultar os próprios pedidos e o seu histórico.

ADMINISTRADOR:
- Aprovar ou recusar requisições.
- Registar entregas e devoluções.
- Gerir equipamentos.
- Gerir utilizadores.
- Gerir stock.
- Consultar todas as requisições.
- Consultar o histórico de operações.

9. SEGURANÇA

- Implementar autenticação com email institucional e palavra-passe.
- Guardar as palavras-passe apenas como hash (ex.: BCrypt),
  nunca em texto simples.
- Proteger as funcionalidades administrativas.
- Validar os dados recebidos.
- Não escrever a palavra-passe da base de dados no código-fonte
  nem a enviar para o GitHub (usar um ficheiro de configuração
  local que esteja no .gitignore).
- Usar um utilizador MySQL com apenas as permissões necessárias.
- Usar consultas parametrizadas (nunca juntar texto do utilizador
  diretamente no SQL).
- Garantir que cada utilizador só acede aos dados autorizados.

10. ESTRUTURA DO PROJETO

Estrutura prevista do repositório PAP-Gestao-Material-Escolar:

SRGMEE.sln
SRGMEE.Desktop/
    Aplicação WPF (ecrãs e navegação)
SRGMEE.Data/
    Acesso à base de dados MySQL (login, catálogo, requisições)
SRGMEE.Data.Testes/
    Testes automáticos contra um MySQL real
database/
    Scripts SQL (tabelas, procedimentos com as regras de stock,
    dados de exemplo, utilizador da aplicação) e testes
instalador/
    publicar.ps1, SRGMEE.iss (Inno Setup) e teste automático
    das janelas
.github/workflows/
    Teste automático num Windows (GitHub Actions)

As regras de stock e de estados das requisições ficam nos
procedimentos da base de dados, por isso não foi preciso um
projeto SRGMEE.Core separado.

11. ESTADO ATUAL

Já existe (repositório PAP-Gestao-Material-Escolar):
- Base de dados MySQL (pasta database/): tabelas, regras de stock,
  dados de exemplo e testes.
- Início de sessão validado na base de dados (hash BCrypt).
- Painel principal com indicadores calculados a partir dos dados.
- Catálogo de material com pesquisa (nome, código, código de barras).
- Nova requisição com leitor de códigos de barras USB e carrinho
  (vários equipamentos, quantidades limitadas ao disponível),
  gravada no MySQL com local, datas, finalidade e observações.
- Consulta das requisições ativas e do histórico (com motivo de recusa).
- Área do administrador: painel, requisições (analisar, aprovar,
  recusar, preparar, entregar, registar devolução), equipamentos
  (criar, editar, desativar, entradas e abates), utilizadores
  (criar, desativar, redefinir palavra-passe) e movimentos de stock.
- Identidade visual verde e branca do Figma.
- Instalador para Windows (SRGMEE-Setup-1.0.0.exe, com o .NET
  incluído) que pede os dados do MySQL e grava a ligação em
  C:\ProgramData\SRGMEE.
- Teste automático num Windows real (GitHub Actions), a cada envio:
  gera e instala o instalador, corre os 41 testes com MySQL, abre a
  aplicação e percorre as janelas do professor (catálogo, leitor de
  códigos de barras, carrinho, envio do pedido, histórico) e do
  administrador (aprovar, entregar, registar devolução, equipamentos,
  utilizadores, movimentos), confirma que o professor vê o pedido
  como «Devolvida», e desinstala. Passou em 15/12/2026.
- Plano de testes manuais da ETAPA 10 (docs/plano-de-testes-etapa-10.md
  no repositório da aplicação), com questionário, ficha de erro e
  etiquetas de códigos de barras para imprimir.

Falta (ETAPA 10):
- Fazer os testes do plano no PC da escola com pessoas (leitor USB
  verdadeiro, aspeto das janelas, facilidade de uso).
- Corrigir o que esses testes mostrarem.

12. MÉTODO DE DESENVOLVIMENTO

Desenvolver o projeto por etapas.

ETAPA 1 (concluída):
Analisar e preservar o design do Figma.

ETAPA 2 (concluída):
Guardar cópias de segurança e preparar os repositórios GitHub.

ETAPA 3 (concluída):
Criar a primeira versão da interface WPF com dados de demonstração.

ETAPA 4 (concluída):
Criar a base de dados MySQL (scripts SQL das tabelas de utilizadores,
equipamentos, requisições e movimentos de stock).

ETAPA 5 (feita; testada automaticamente no Windows):
Criar a camada de acesso a dados em C# e substituir os dados de
demonstração por dados reais.

ETAPA 6 (feita; testada automaticamente no Windows):
Implementar autenticação e permissões (professor e administrador).

ETAPA 7 (feita; testada automaticamente no Windows):
Implementar o scanner USB e o carrinho.

ETAPA 8 (feita; testada automaticamente no Windows):
Implementar o ciclo das requisições (aprovação, entrega, devolução)
e as regras de stock.

ETAPA 9 (feita; testada automaticamente no Windows):
Implementar a gestão de equipamentos, utilizadores e o histórico.

ETAPA 10 (em curso: plano de testes pronto, falta fazê-los com pessoas):
Testar as funcionalidades e corrigir erros.

ETAPA 11 (feita; testada automaticamente no Windows):
Criar o instalador da aplicação para Windows.

Não tentar implementar todas as funcionalidades ao mesmo tempo.

13. REGRAS IMPORTANTES PARA CONTINUAR O PROJETO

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

14. QUESTÕES EM ABERTO

- Ligação à base de dados: nesta fase a aplicação WPF liga-se
  diretamente ao MySQL. Isto obriga a guardar credenciais da base
  de dados em cada computador. Se for preciso mais segurança,
  pode ser criada mais tarde uma API em ASP.NET Core entre a
  aplicação e a base de dados.
- Onde fica alojado o servidor MySQL (computador da escola,
  servidor da escola ou serviço na nuvem).
- Modelo concreto do leitor de códigos de barras USB.
