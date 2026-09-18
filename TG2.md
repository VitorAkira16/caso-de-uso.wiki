<img width="1226" height="1262" alt="image" src="https://github.com/user-attachments/assets/ecc470b6-0716-4643-b43d-bbe9ebeabfdf" />


## Explicação das telas

sociação entre o Protótipo e o Diagrama de Domínio

O protótipo desenvolvido representa visualmente as funcionalidades definidas no modelo de domínio, garantindo que cada tela corresponda às entidades e relacionamentos do sistema.

# 1. Tela de Login → Entidade Usuário

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/a74429c8-4538-4c95-b1a1-55c625b94684" />


A tela inicial de login está diretamente associada à entidade Usuário, permitindo a autenticação por meio dos atributos email e senha. Essa tela representa o ponto de entrada do sistema, onde o usuário acessa suas informações financeiras.

# 2. Tela Principal (Home) → Conta / Usuário / ResumoMensal

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/c55476b5-f592-4fa9-ad82-53382dc1193b" />


A tela principal apresenta uma visão geral do sistema e está associada a múltiplas entidades:

Conta: exibe informações como saldo, agência, número e titular Usuário: identifica o usuário logado ResumoMensal: fornece acesso ao resumo financeiro do período

Além disso, essa tela centraliza a navegação para as demais funcionalidades, como transações, cartões, limites e metas.

# 3. Tela de Resumo Mensal → ResumoMensal / Transação

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/0ff78351-bae2-4a5b-90a7-644cd81e7cc1" />


A tela de resumo mensal está diretamente associada à entidade ResumoMensal, apresentando:

total de receitas (entradas) total de despesas (saídas) saldo (resultado)

Esses dados são consolidados a partir das Transações, conforme o relacionamento "consolida" presente no diagrama.

# 4. Tela de Transações → Transação / Categoria / Conta

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/9ada695b-3d43-4d54-ad57-612965a8cb3c" />

A tela de transações está associada à entidade Transação, sendo responsável por exibir o histórico financeiro.

Cada transação apresentada contém:

dataHora valor formaPagamento tipoTransacao

Além disso, as transações:

são vinculadas a uma Conta (registro financeiro) são classificadas por uma Categoria, conforme o relacionamento "classifica"

# 5. Tela de Cartões → CartaoCredito / CartaoDebito / Conta / FaturaCartao

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/90f70c0c-f53b-476c-8066-8cd651de77bf" />


A tela de cartões está associada às entidades:

CartaoCredito CartaoDebito

Ambas vinculadas à entidade Conta, conforme o relacionamento "vincula".

Para o cartão de crédito, também há associação com:

FaturaCartao, exibindo informações como valor da fatura, limite disponível e datas

As transações realizadas no crédito compõem a fatura, conforme o relacionamento "compõe".

# 6. Controle de Limite de Gastos → LimiteGasto / Categoria

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/8e0d300a-dbd0-430f-a4ef-94a990a38650" />

A funcionalidade de definição de limite de gastos, presente na tela principal, está associada à entidade LimiteGasto.

Permite ao usuário:

definir um valor limite estabelecer um período opcionalmente associar a uma Categoria

Essa relação corresponde ao vínculo "aplica-se a" no diagrama.

# 7. Meta de Economia → MetaEconomia / Usuário

<img width="903" height="1815" alt="image" src="https://github.com/user-attachments/assets/84354bcd-2d4c-4335-9679-b5f3b9717a5c" />


A funcionalidade de meta de economia está associada à entidade MetaEconomia, sendo definida pelo usuário.

Permite:

definir um valor objetivo acompanhar o progresso da economia

Essa funcionalidade auxilia no planejamento financeiro do usuário.

# 8. Integração Geral (Coerência com o Domínio)

O protótipo reflete corretamente os principais relacionamentos do modelo de domínio:

<img width="4200" height="7386" alt="image" src="https://github.com/user-attachments/assets/0ca7a92f-971a-4618-a6da-8c1044cf0744" />


O Usuário é titular de uma ou mais Contas A Conta registra Transações As Transações são classificadas por Categoria As transações de crédito compõem a FaturaCartao O ResumoMensal consolida todas as transações O usuário define Limites de Gasto e Metas de Economia

Dessa forma, o protótipo mantém consistência com o modelo conceitual, representando adequadamente as interações do usuário com o sistema.