<img width="1600" height="788" alt="image" src="https://github.com/user-attachments/assets/7899b63d-c9cf-4091-9b4e-34ed5586f2b3" />

# Descrição da Aplicação dos Padrões GRASP

Os padrões **GRASP (General Responsibility Assignment Software Patterns)** foram incorporados ao sistema de **Controle de Gastos Pessoais** com a finalidade de estabelecer uma distribuição adequada das responsabilidades entre as classes participantes do caso de uso principal, denominado *“Registrar Despesa”*.

A adoção desses padrões permite desenvolver uma estrutura mais organizada, flexível e de fácil manutenção, além de favorecer a reutilização de componentes e a aplicação dos princípios da programação orientada a objetos.

---

# 1. Controller (Controlador)

O padrão **GRASP Controller** está representado pela classe `ControladorDespesa`.

Sua principal função consiste em receber as requisições originadas na interface `TelaRegistrarDespesa` e administrar as etapas necessárias para a execução do caso de uso.

Conforme apresentado no diagrama de sequência, essa classe estabelece a comunicação entre a interface e os demais componentes do sistema, desempenhando as seguintes atividades:

- Receber os dados da despesa preenchidos pelo usuário;
- Direcionar as informações para as classes responsáveis pelo processamento;
- Solicitar a gravação dos dados fornecidos;
- Encaminhar o retorno da operação para a interface, informando seu resultado.

## Justificativa da aplicação

A utilização do padrão **Controller** tem como propósito impedir que a interface fique responsável pela execução das regras de negócio, transferindo o gerenciamento das operações para uma classe específica.

Essa abordagem favorece a separação das responsabilidades, melhora a estrutura interna da aplicação e diminui a dependência entre os elementos visuais e as funcionalidades do sistema.

---

# 2. Creator (Criador)

O padrão **GRASP Creator** foi empregado na criação dos objetos de despesa, atribuindo essa responsabilidade à classe `DespesasService`.

Durante a execução do caso de uso, essa classe recebe as informações encaminhadas pelo controlador e utiliza esses dados para construir uma nova instância de despesa. Posteriormente, a operação de armazenamento é solicitada ao repositório responsável pela persistência.

Dessa maneira, o padrão pode ser identificado na etapa em que uma nova despesa é instanciada com base nos dados informados pelo usuário.

## Justificativa da aplicação

A escolha da classe `DespesasService` para desempenhar essa função ocorre porque ela recebe e concentra as informações necessárias para realizar a criação do objeto.

Com isso, obtém-se uma melhor organização do processo de instanciação, uma distribuição mais adequada das funções e uma estrutura que evita a concentração de operações em uma única classe.

---

# 3. Information Expert (Especialista em Informação)

O padrão **Information Expert** foi aplicado às classes que possuem conhecimento sobre os dados utilizados no gerenciamento das despesas.

Nesse contexto, a classe de serviço trabalha diretamente com as informações relacionadas ao registro financeiro, incluindo:

- Valor da despesa;
- Categoria correspondente;
- Descrição do lançamento;
- Data em que o gasto foi realizado.

Como esses atributos fazem parte das informações que caracterizam uma despesa, o tratamento dos dados é direcionado aos componentes que possuem conhecimento sobre eles.

## Justificativa da aplicação

A aplicação desse padrão busca atribuir cada atividade à classe que dispõe das informações necessárias para executá-la corretamente.

Essa distribuição contribui para aumentar a coesão dos componentes, facilitar a compreensão da estrutura do sistema e tornar a organização das responsabilidades mais consistente.

---

# 4. Low Coupling (Baixo Acoplamento)

Na construção do sistema, foi considerado o princípio de **baixo acoplamento**, buscando limitar as dependências existentes entre as diferentes classes.

Cada componente apresenta uma função determinada e mantém comunicação apenas com os elementos necessários para realizar suas operações.

Essa característica pode ser observada nos seguintes exemplos do diagrama:

- A interface gráfica não realiza acesso direto ao banco de dados;
- O controlador não executa diretamente os procedimentos de armazenamento;
- A responsabilidade pela persistência dos registros é atribuída ao `RepositorioDespesa`;
- A comunicação com o banco de dados fica sob responsabilidade da camada `despesasDAO`.

## Justificativa da aplicação

O princípio **Low Coupling** foi adotado para diminuir a dependência entre os componentes, permitindo que modificações em determinada classe provoquem o menor impacto possível nas demais.

Como resultado, a aplicação apresenta maior facilidade para receber atualizações, passar por manutenções e incorporar novas funcionalidades.

---

# 5. High Cohesion (Alta Coesão)

Outro princípio considerado na estruturação do sistema foi o de **alta coesão**, que busca manter as classes concentradas em atividades relacionadas às suas finalidades.

As responsabilidades foram organizadas da seguinte maneira:

- `TelaRegistrarDespesa` → responsável pela interação e coleta de informações do usuário;
- `ControladorDespesa` → encarregado de coordenar a execução do caso de uso;
- `DespesasService` → responsável pelo processamento das operações relacionadas às despesas;
- `RepositorioDespesa` → encarregado de gerenciar a persistência dos registros;
- `despesasDAO` → responsável pela comunicação e execução das operações junto ao banco de dados.

## Justificativa da aplicação

A adoção do princípio **High Cohesion** tem como objetivo evitar que uma mesma classe acumule funções que não estejam diretamente relacionadas à sua finalidade.

Essa organização torna a estrutura do projeto mais compreensível, facilita a identificação de responsabilidades e contribui para a manutenção e reutilização dos componentes.

---

# Conclusão

A implementação dos padrões **GRASP** no sistema de Controle de Gastos Pessoais possibilitou organizar e distribuir as responsabilidades entre as classes envolvidas no caso de uso *“Registrar Despesa”*.

A aplicação desses princípios contribui para uma arquitetura mais estruturada, na qual cada componente desempenha uma função específica, respeitando a separação de responsabilidades e reduzindo dependências desnecessárias.

Dessa forma, o projeto apresenta características importantes, como organização, modularidade, flexibilidade e facilidade de manutenção. Além disso, a utilização dos padrões GRASP fortalece a qualidade da modelagem orientada a objetos e demonstra a aplicação de conceitos fundamentais da Engenharia de Software no desenvolvimento de sistemas.