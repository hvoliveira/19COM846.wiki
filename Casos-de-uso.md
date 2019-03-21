## 1. Cadastrar colaborador

### Ator:

* Administrador

### Pré-condição:

* O administrador deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador seleciona cadastrar novo usuário

* Dentre os tipos disponíveis (aluno, colaborador e administrador), o usuário escolhe colaborador

* O administrador fornece nome, telefone, e-mail e senha do colaborador que deseja cadastrar

* Após a confirmação do administrador um novo colaborador é criado

### Fluxo de eventos secundário:

* A qualquer momento o administrador pode cancelar o cadastro de um novo colaborador

* O sistema verifica se o e-mail e o telefone são válidos



## 2. Cadastrar administrador

### Ator:

* Administrador

### Pré-condição:

* O administrador deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador seleciona cadastrar novo usuário

* Dentre os tipos disponíveis (aluno, colaborador e administrador), o usuário escolhe administrador

* O administrador fornece nome, telefone, e-mail e senha do administrador que deseja cadastrar

* Após a confirmação do administrador um novo administrador é criado

#### Fluxo de eventos secundário:

* A qualquer momento o administrador pode cancelar o cadastro de um novo administrador

* O sistema verifica se o e-mail e o telefone são válidos



## 3. Cadastrar aluno

### Ator:

* Administrador/Colaborador

### Pré-condição:

* O colaborador/administrador deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o colaborador/administrador seleciona cadastrar novo usuário

* Dentre os tipos disponíveis (aluno, colaborador e administrador), o usuário escolhe aluno

* O colaborador/administrador fornece nome, telefone, cep, e-mail e senha do aluno que deseja cadastrar

* Após a confirmação do colaborador/administrador um novo usuário aluno é criado com um número de registro aleatório

* Em seguida, o colaborador/administrador seleciona as turmas onde o aluno está cadastrado

* Confirma que selecionou as turmas corretas, resultando no aluno sendo adicionado a uma lista de inscritos na turma

### Fluxo de eventos secundário:

* A qualquer momento o administrador pode cancelar o cadastro de um novo aluno

* O sistema verifica se o e-mail, cep e o telefone são válidos

* O sistema verifica se a turma existe e é válida



## 4. Cadastrar turma

### Ator:

* Administrador

### Pré-condição:

* O administrador deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador seleciona cadastrar nova turma

* O administrador define um nome para a turma, descrição e o horário da turma

* Após a confirmação do administrador uma nova turma é criada

### Fluxo de eventos secundário:

* A qualquer momento o administrador pode cancelar o cadastro de uma nova turma

* O sistema verifica se o horário da turma é valido



## 4. Acessar relatório de presença de uma turma

### Ator:

* Administrador/Colaborador

### Pré-condição:

* O administrador/colaborador deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador/colaborador seleciona uma turma

* O administrador/colaborador seleciona a opção de gerar relatório de presenças

* O administrador/colaborador define o período em que deseja ver o relatório de presença

* Em seguida, escolhe se deseja baixar o relatório no celular ou se deseja enviar para uma lista de e-mails

* Se for escolhido enviar por e-mail dele o arquivo em Excel (???)

* O administrador/colaborador confirma sua escolha e o relatório é enviado

### Fluxo de eventos secundário:

* A qualquer momento o administrador pode cancelar a solicitação do relatório

* O sistema verifica se os e-mails informados são validos

## 6. Fazer chamada

### Ator:

* Administrador/Colaborador

### Pré-condição:

* O colaborador deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador/colaborador seleciona fazer chamada

* O administrador/colaborador escolhe a turma que deseja fazer chamada

* Em sequência marca os alunos presentes, podendo procurá-los na lista da turma ou diretamente pelo nome ou pelo número do registro do aluno

* Ao selecionar o aluno, o sistema exibe um _feedback_ visual e marca a presença

### Fluxo de eventos secundário:

* A qualquer momento, o usuário pode encerrar a chamada



## 7. Fazer rechamada

### Ator:

* Administrador/Colaborador

### Pré-condição:

* O colaborador deve ter feito “log-in” e obtido autorização do sistema
* Uma chamada deve ter sido feita no mesmo dia para a turma selecionada

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador/colaborador seleciona fazer rechamada

* O administrador/colaborador escolhe a turma que deseja fazer rechamada

* Em sequência marca os alunos presentes, agora apenas na lista de alunos presentes na chamada inicial

* Ao selecionar o aluno, o sistema exibe um _feedback_ visual e marca a presença

### Fluxo de eventos secundário:

* A qualquer momento, o usuário pode encerrar a chamada

***
