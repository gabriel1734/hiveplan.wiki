Aqui está o conteúdo revisado com algumas correções e sugestões de formatação para o Markdown.

---

# Diagrama de Casos de Uso
![case](https://github.com/user-attachments/assets/caeee9fd-1987-4c93-9219-f467c8123dda)

---

Aqui está o texto ajustado para o contexto do novo diagrama de casos de uso e requisitos atualizados:

---

### Atores e Serviços
- **Usuário**: Principal ator que interage com todos os casos de uso do sistema.

### Casos de Uso
1. **Agendar Compromisso (UC01)**: Inclui o caso de "Exibir Compromissos no Painel" para garantir que o novo compromisso seja visualizado imediatamente após ser agendado.
2. **Exibir Compromissos no Painel (UC02)**: Mostra os compromissos agendados para o dia atual, com informações atualizadas a partir do banco de dados.
3. **Gerenciar Serviços (UC03)**: Permite a criação, edição e exclusão de serviços disponíveis, com todas as alterações refletidas no banco de dados.
4. **Associar Colaboradores a Serviços (UC04)**: Relaciona colaboradores aos serviços com base em afinidades, armazenando essas associações para utilização nos agendamentos.
5. **Gerenciar Atendimentos (UC05)**: Garante que os atendimentos sejam gerenciados corretamente, atualizando a lista de compromissos e notificando o usuário ao final do processo.
6. **Configurar Primeira Utilização (UC06)**: Realiza as configurações iniciais do sistema, solicitando informações obrigatórias e armazenando os dados no banco.
7. **Alterar Configurações (UC07)**: Permite ao usuário modificar as configurações cadastradas, como nome do estabelecimento e logotipo, com persistência no banco de dados.
8. **Importar Serviços Comuns (UC08)**: Disponibiliza uma lista de serviços comuns ao ramo de atividade do estabelecimento, adicionando os serviços importados ao banco de dados.
9. **Alterar Tema do Aplicativo (UC09)**: Permite a personalização visual do sistema, armazenando a preferência de tema no banco de dados.
10. **Compartilhar Informações de Atendimento (UC10)**: Oferece uma opção para o usuário copiar ou compartilhar um texto com os detalhes do atendimento, sem alterar os dados no banco.
11. **Listar e Filtrar Clientes (UC11)**: Exibe uma lista de clientes atendidos, permitindo a ordenação e a filtragem por critérios específicos, com dados recuperados do banco.
12. **Realizar Backup (UC12)**: Gera um arquivo de backup contendo todos os dados e configurações do sistema, permitindo que o arquivo seja armazenado ou compartilhado.
13. **Restaurar Backup (UC13)**: Restaura os dados do sistema a partir de um arquivo de backup selecionado, descartando os dados atuais e retornando ao estado salvo no backup.
14. **Reinicializar Aplicativo (UC14)**: Remove todos os dados do sistema e retorna às configurações iniciais, solicitando autenticação do usuário antes de concluir a operação.

---