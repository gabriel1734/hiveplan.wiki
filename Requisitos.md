# Requisitos Funcionais:

## RF01 - Marcar Agendamento
- O aplicativo oferece funcionalidades para a criação, edição e exclusão de agendamentos.

### Função:
- O sistema deve permitir ao usuário criar um agendamento, definindo o dia, mês e hora desejados.

### Descrição:
- Na tela inicial, ao clicar no ícone com o símbolo de um "+", o usuário será direcionado a uma tela onde poderá inserir o nome e ajustar a data e hora do agendamento.

### Entradas:
- **Cliente**: ID ou nome do cliente.
- **Serviço**: ID ou nome do serviço.
- **Profissional**: ID ou nome do profissional.
- **Data**: Data do agendamento (formato: YYYY-MM-DD).
- **Hora**: Hora do agendamento (formato: HH:MM).
- **Observações**: Campo opcional para adicionar informações adicionais sobre o agendamento.

### Origem:
- **Usuário**: A pessoa que está utilizando o sistema.

### Saída:
- **Confirmação**: Mensagem informando que o agendamento foi marcado com sucesso ou indicando algum erro (ex.: horário indisponível, cliente não encontrado).
- **Atualização da agenda**: A agenda do profissional e do cliente deve ser atualizada para refletir o novo agendamento.

### Destino:
- A informação do novo agendamento será armazenada no banco de dados do sistema e poderá ser utilizada para gerar relatórios, notificações e outras funcionalidades.

### Pós-condição:
- Um novo registro de agendamento deve ser criado no banco de dados.
- A agenda do profissional deve ser atualizada.

### Efeitos colaterais:
- A capacidade de armazenamento do banco de dados pode ser consumida com a inserção de novos registros.

# Diagrama de Sequência:
![image](https://github.com/user-attachments/assets/c550dca3-b11b-46a9-8738-8c1f1f5bc2f3)


---

## RF02 - Exibir Agendamento no Painel
Ao iniciar o aplicativo, o usuário é recebido pela tela inicial, com uma visão geral dos agendamentos do dia.

### Função:
- Interface principal contendo atalho para todas as outras funcionalidades de forma fácil e intuitiva.

### Descrição:
- O painel de controle é uma interface centralizada que oferece ao administrador uma visão geral das operações e permite a gestão de diversos aspectos do sistema de agendamento.

# Diagrama de sequência:
![image](https://github.com/user-attachments/assets/c12c2d42-5530-480b-a3b9-737b1396dca4)


---

# Requisitos Não Funcionais:

## RNF01:
- O aplicativo deve ser compatível com dispositivos móveis com sistema operacional iOS 15.8.3 ou superior e Android 9 Pie ou superior.

## RNF02:
- O tempo máximo de execução para qualquer funcionalidade do aplicativo é de 10 segundos.

## RNF03:
- Não é necessária conexão com a internet para o funcionamento completo do aplicativo.
