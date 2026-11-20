<img width="1192" height="762" alt="image" src="https://github.com/user-attachments/assets/baeb01e4-47e3-42a6-9429-4f3703a333df" />

# --- Descrição dos Componentes ---

## InterfaceUsuario
Responsável pela interação entre o usuário e o sistema. Permite o acesso às funcionalidades disponíveis, como autenticação, gerenciamento financeiro, consulta de relatórios e acompanhamento dos limites de gastos.

## Autenticador
Responsável por validar as credenciais dos usuários e controlar o acesso ao sistema. Garante que apenas usuários autenticados possam utilizar as funcionalidades financeiras da aplicação.

## GerenciadorFinanceiro
É o núcleo do sistema. Gerencia receitas, despesas e saldo, além de realizar os cálculos automáticos relacionados às movimentações financeiras dos usuários.

## GerenciadorCategorias
Responsável pelo gerenciamento das categorias financeiras. Permite organizar e classificar as transações em categorias pré-definidas ou criadas pelo próprio usuário.

## GerenciadorRelatorios
Responsável pela geração de relatórios e resumos financeiros. Reúne informações de receitas, despesas e saldo para apresentar análises ao usuário.

## GerenciadorLimites
Responsável pelo controle dos limites de gastos definidos pelo usuário. Monitora as despesas e ajuda no acompanhamento financeiro com base nesses limites.

## SGBD
Responsável pelo armazenamento persistente dos dados do sistema. Armazena, recupera e gerencia as informações de usuários, transações, categorias, limites e relatórios.


# --- Conexões entre Componentes ---

## InterfaceUsuario e Autenticador
A InterfaceUsuario atua como requerente, pois precisa do serviço de autenticação para liberar o acesso ao sistema. O Autenticador atua como provedor, oferecendo a validação de credenciais e o controle de acesso dos usuários.

## InterfaceUsuario e GerenciadorFinanceiro
A InterfaceUsuario atua como requerente ao solicitar operações financeiras, como o cadastro de receitas e despesas. O GerenciadorFinanceiro atua como provedor, processando e controlando essas informações.

## InterfaceUsuario e GerenciadorRelatorios
A InterfaceUsuario atua como requerente ao solicitar a visualização de relatórios. O GerenciadorRelatorios atua como provedor, gerando e organizando as informações financeiras consolidadas.

## InterfaceUsuario e GerenciadorLimites
A InterfaceUsuario atua como requerente ao permitir que o usuário configure e acompanhe seus limites de gastos. O GerenciadorLimites atua como provedor, realizando o controle e o monitoramento desses limites.

## GerenciadorFinanceiro e GerenciadorCategorias
O GerenciadorFinanceiro atua como requerente, pois depende das categorias para organizar e classificar as receitas e despesas registradas. O GerenciadorCategorias atua como provedor, gerenciando e disponibilizando as categorias financeiras.

## GerenciadorFinanceiro e GerenciadorRelatorios
O GerenciadorRelatorios atua como requerente, pois precisa acessar os dados financeiros processados para gerar relatórios e resumos mensais. O GerenciadorFinanceiro atua como provedor, fornecendo essas informações.

## GerenciadorFinanceiro e GerenciadorLimites
O GerenciadorLimites atua como requerente, pois depende das informações financeiras registradas para validar e monitorar os limites de gastos. O GerenciadorFinanceiro atua como provedor, fornecendo os dados de receitas e despesas usados nesse controle.

## GerenciadorFinanceiro e SGBD
O GerenciadorFinanceiro atua como requerente ao precisar armazenar e recuperar informações financeiras. O SGBD atua como provedor, oferecendo os serviços de persistência e gerenciamento de dados.

## GerenciadorRelatorios e SGBD
O GerenciadorRelatorios atua como requerente ao consultar os dados históricos e financeiros armazenados para montar os relatórios. O SGBD atua como provedor, dando acesso aos dados necessários para as análises.

## GerenciadorLimites e SGBD
O GerenciadorLimites atua como requerente ao armazenar e recuperar as informações sobre os limites de gastos definidos pelo usuário. O SGBD atua como provedor, oferecendo a persistência desses dados.

## GerenciadorCategorias e SGBD
O GerenciadorCategorias atua como requerente ao precisar armazenar e consultar as categorias cadastradas. O SGBD atua como provedor, oferecendo o armazenamento e a recuperação dessas informações.

## Autenticador e SGBD
O Autenticador atua como requerente ao consultar os dados dos usuários cadastrados para validar as credenciais de acesso. O SGBD atua como provedor, armazenando e recuperando as informações de autenticação.

## Autenticador e GerenciadorFinanceiro
O GerenciadorFinanceiro atua como requerente, pois depende da validação de identidade feita pelo Autenticador para liberar o acesso às funcionalidades financeiras. O Autenticador atua como provedor, oferecendo os serviços de autenticação e autorização dos usuários.