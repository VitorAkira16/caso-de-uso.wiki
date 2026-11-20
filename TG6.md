<img width="1359" height="1600" alt="image" src="https://github.com/user-attachments/assets/89e3a23e-40dd-442e-8c95-745ccc9eca2e" />

# Arquitetura Lógica: Diagrama de Pacotes

## Descrição
Este documento apresenta o Diagrama de Pacotes do sistema de Controle de Gastos Pessoais, que mostra a arquitetura lógica da aplicação organizada em camadas. O objetivo é agrupar os componentes em pacotes coesos, deixar claras as dependências entre eles e garantir uma estrutura modular, fácil de manter e de evoluir.

## Arquitetura em Camadas
O sistema foi dividido em quatro camadas, cada uma com responsabilidades bem definidas:

## Apresentação
Responsável pela interação direta com o usuário. Reúne as interfaces gráficas do sistema:

UIAutenticar – tela de login e autenticação do usuário
UIRegistrarDespesa – tela de registro de despesas
UIRelatorio – tela de visualização dos relatórios financeiros

## Aplicação
Recebe as requisições da camada de Apresentação e coordena o fluxo de cada caso de uso, seguindo o padrão GRASP Controller:

ControladorAutenticacao – coordena a autenticação e depende do pacote Usuario
ControladorDespesa – coordena o registro de despesas e depende dos pacotes Despesa e Categoria
ControladorRelatorio – coordena a geração de relatórios e depende dos pacotes Relatorio, Despesa e Usuario

## Negócio
Contém as entidades e as regras de negócio do sistema, seguindo os padrões GRASP Information Expert e High Cohesion:

Usuario – representa o usuário autenticado
Despesa – representa uma despesa registrada, com valor, data, categoria e descrição
Categoria – representa a classificação de uma despesa
Relatorio – representa o relatório financeiro consolidado, com receitas, despesas e saldo

## Persistência
Responsável pelo acesso aos dados e pelo armazenamento, mantendo a lógica do banco de dados separada das outras camadas:

DAOUsuario – acesso aos dados dos usuários
DAODespesa – acesso aos dados das despesas
DAOCategoria – acesso aos dados das categorias
DAORelatorio – acesso aos dados dos relatórios

## Dependências entre Camadas
As dependências seguem sempre de cima para baixo, o que garante o princípio de baixo acoplamento (Low Coupling):

Apresentação depende de Aplicação
Aplicação depende de Negócio
Negócio depende de Persistência

Nenhuma camada inferior conhece as camadas superiores nem depende delas. Isso facilita a manutenção, a troca de componentes e a evolução do sistema.

## Padrões GRASP Aplicados

A organização dos pacotes reflete diretamente os padrões GRASP descritos no TG4:

| Padrão | Onde foi aplicado |
|---|---|
| Controller | Camada de Aplicação – cada controlador coordena um caso de uso |
| Information Expert | Camada de Negócio – cada entidade gerencia seus próprios dados |
| Low Coupling | Dependências apenas entre camadas adjacentes |
| High Cohesion | Cada pacote possui uma única responsabilidade bem definida |
| Creator | ControladorDespesa delega a criação da despesa à camada de Negócio |