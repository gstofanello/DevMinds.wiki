# Modelos de interação com aplicação de padrões GRASP
* Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
* Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
* Descreva como os padrões foram aplicados e o motivo de sua utilização.


![diagramSequence](https://github.com/gstofanello/DevMinds/assets/126465879/6e8372af-d9e0-449c-a120-954f05550b78)

### Padrões GRASP utilizados

Padrão Controlador - 
* Foi adicionado uma classe ContratoControle para ser a classe controladora de todos os eventos do sistema, para assim aumentar as possibilidades de reutilização e de interfaces “plugáveis”; e melhorar a visualização das atividades e operações dentro de um caso de uso.

Padrão Criador -
* Foram criadas novas instâncias a partir de classes consideradas responsáveis pela criação, Agenda cria cuidador pois agenda contem um Cuidador, Contrato tem os dados iniciais da Fatura e ContratoControle usa de forma próxima Contrato.


Padrão Especialista da Informação - 
* Padrão especialista da informação: foi utilizado o padrão especialista da informação pois foi solicitado tipos de planos na classe Plano.