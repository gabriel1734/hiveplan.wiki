# Requisito Funcional 01- Marcar Agendamento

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
![image](https://github.com/user-attachments/assets/3edd31e0-12e3-4770-be2b-5b1abee6472c)


# Requisito Funcional 02: exibir agendamento ao Painel 

## Função: 
- interface principal contendo atalho para todas as outras aplicações de forma fácil e intuitiva para o usuário

## Descrição:
- O painel de controle é uma interface centralizada que oferece ao administrador do sistema uma visão geral das operações e permite a gestão de diversos aspectos do sistema de agendamento.



 





