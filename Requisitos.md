# Requisitos Funcionais:
# RF01- Marcar Agendamento
- O aplicativo oferece funcionalidades para a criação, edição e exclusão de agendamentos

## Função: 
- o sistema deve permitir ao usuário criar um agendamento na aplicação que possa definir o dia, mês e hora que o usuário quer realizar o agendamento.

## Descrição: 
- Na tela inicial ao usuário clicar no ícone com o símbolo de um "+", Ele será direcionado a uma tela que ele poderá colocar o nome e ajustar a data e hora do agendamento

## Entradas: 
Cliente: ID ou nome do cliente.
Serviço: ID ou nome do serviço.
Profissional: ID ou nome do profissional.
Data: Data do agendamento (formato: YYYY-MM-DD).
Hora: Hora do agendamento (formato: HH:MM).
Observações: Campo opcional para adicionar informações adicionais sobre o agendamento.


## Origem:
- Usuário: A pessoa que está utilizando o sistema.


## Saída:
- Confirmação: Mensagem informando que o agendamento foi marcado com sucesso ou indicando algum erro (e.g., horário indisponível, cliente não encontrado).
Atualização da agenda: A agenda do profissional e do cliente deve ser atualizada para refletir o novo agendamento.

## Destino:
- A informação do novo agendamento será armazenada no banco de dados do sistema e poderá ser utilizada para gerar relatórios, notificações e outras funcionalidades.

## Pós-Condição:
 - Um novo registro de agendamento deve ser criado no banco de dados.
- As agendas do profissional devem ser atualizadas.

## Efeitos Colaterais:
- A capacidade de armazenamento do banco de dados pode ser consumida com a inserção de novos registros.

# RF02: exibir agendamento ao Painel 
Ao iniciar o aplicativo, o usuário é recebido pela tela inicial, com uma visão geral dos agendamentos do dia
## Função: 
- interface principal contendo atalho para todas as outras aplicações de forma fácil e intuitiva para o usuário

## Descrição:
- O painel de controle é uma interface centralizada que oferece ao administrador do sistema uma visão geral das operações e permite a gestão de diversos aspectos do sistema de agendamento.



 


# Requisitos Não Funcionais:
# RNF01:
- O aplicativo exige um ambiente de execução em dispositivos móveis com sistema operacional iOS 15.8.3 ou superior e Android 9 Pie ou superior.

# RNF02:
- O tempo máximo de execução para qualquer funcionalidade do aplicativo é de 10 segundos.

# RNF02:
- Não é necessária conexão com a internet para o funcionamento completo do aplicativo.






 





