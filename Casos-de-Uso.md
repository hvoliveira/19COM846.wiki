# Índice
1. [Cadastrar colaborador](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#1-cadastrar-colaborador)
2. [Cadastrar administrador](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#2-cadastrar-administrador)
3. [Cadastrar aluno](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#3-cadastrar-aluno)
4. [Cadastrar turma](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#4-cadastrar-turma)
5. [Acessar relatório de presença de uma turma](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#5-acessar-relat%C3%B3rio-de-presen%C3%A7a-de-uma-turma)
6. [Fazer chamada](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#6-fazer-chamada)
7. [Fazer rechamada](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#7-fazer-rechamada)
8. [Cadastrar nota](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#8-cadastrar-nota)
9. [Cadastrar-se](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#9-cadastrar-se)
10. [Consultar presenças](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#10-consultar-presen%C3%A7as)
11. [Visualizar perfil próprio](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#14-editar-perfil-de-colaborador)
11. [Editar perfil próprio](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#12-editar-perfil-pr%C3%B3prio)
12. [Editar perfil de aluno](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#13-editar-perfil-de-aluno)
13. [Editar perfil de colaborador](https://github.com/hvoliveira/19COM846/wiki/Casos-de-uso#14-editar-perfil-de-colaborador)
15. [Diagrama de casos de uso](https://github.com/hvoliveira/19COM846/wiki/Casos-de-Uso#15-diagrama-de-casos-de-uso)

***

## 1. Cadastrar colaborador

### Ator:

* Administrador

### Pré-condição:

* O usuário deve ter feito “log-in” e obtido autorização do sistema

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

* O usuário deve ter feito “log-in” e obtido autorização do sistema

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

* O usuário deve ter feito “log-in” e obtido autorização do sistema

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

* O usuário deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador seleciona cadastrar nova turma

* O administrador define um nome para a turma, descrição e o horário da turma

* Após a confirmação do administrador uma nova turma é criada

### Fluxo de eventos secundário:

* A qualquer momento o administrador pode cancelar o cadastro de uma nova turma

* O sistema verifica se o horário da turma é valido



## 5. Acessar relatório de presença de uma turma

### Ator:

* Administrador/Colaborador

### Pré-condição:

* O usuário deve ter feito “log-in” e obtido autorização do sistema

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

* O usuário deve ter feito “log-in” e obtido autorização do sistema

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

* O usuário deve ter feito “log-in” e obtido autorização do sistema
* Uma chamada deve ter sido feita no mesmo dia para a turma selecionada

### Fluxo de eventos primário:

* O caso de uso começa quando o administrador/colaborador seleciona fazer rechamada

* O administrador/colaborador escolhe a turma que deseja fazer rechamada

* Em sequência marca os alunos presentes, agora apenas na lista de alunos presentes na chamada inicial

* Ao selecionar o aluno, o sistema exibe um _feedback_ visual e marca a presença

### Fluxo de eventos secundário:

* A qualquer momento, o usuário pode encerrar a chamada


## 8. Cadastrar nota

### Ator:

* Administrador/Colaborador

### Pré-condições

* O usuário deve ter feito “log-in” e obtido autorização do sistema
* O usuário deve ter selecionado a turma desejada

### Fluxo de eventos primário:

* O usuário seleciona a opção cadastrar nota
* O sistema mostra a lista de alunos da turma
* O usuário seleciona o aluno desejado e o sistema mostra um dialog com campo para digitar a nota
* O usuário digita a nota e confirma
* Repete-se o processo para todos os alunos da turma

### Fluxo de eventos secundário:

* Se o usuário não digitar uma nota, o sistema entenderá que o aluno não fez a prova
* O sistema pedirá a confirmação de que o aluno não fez a prova


## 9. Cadastrar-se

### Ator:

* Aluno

### Pré-condições

* Nenhuma

### Fluxo de eventos primário

* O usuário acessa o sistema e escolhe a opção de cadastrar-se
* O usuário preenche o formulário de cadastro de aluno (nome, telefone, cep, e-mail e senha) e confirma o cadastro
* O sistema exibe uma mensagem de sucesso e loga o usuário no sistema

### Fluxo de eventos secundário

* O cadastro não será permitido enquanto algum dos dados inseridos não seja válido (por formato ou repetição no sistema)

## 10. Consultar presenças

### Ator:

* Aluno

### Pré-condições

* O usuário deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário

* O usuário escolhe a opção consultar presenças
* O sistema mostrará uma lista de todas as aulas ministradas até então, e o status de presença do aluno para cada uma delas

### Fluxo de eventos secundário

* Não há

## 11. Visualizar perfil próprio

### Ator:

* Administrador/Colaborador/Aluno

### Pré-condições

* O usuário deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário

* O usuário escolhe a opção perfil
* O sistema exibe o perfil do usuário logado e um botão de edição

### Fluxo de eventos secundário

* Não há

## 12. Editar perfil próprio

### Ator:

* Administrador/Colaborador/Aluno

### Pré-condições

* O usuário deve ter feito “log-in” e obtido autorização do sistema
* O usuário deve estar na tela de seu perfil

### Fluxo de eventos primário

* O usuário escolhe a opção editar perfil
* O usuário insere novos valores para os dados desejados
* O usuário confirma as alterações
* O sistema volta à tela de perfil, agora atualizado

### Fluxo de eventos secundário

* As atualizações não serão feitas enquanto algum dos dados inseridos for inválido (por formato ou repetição no sistema)

## 13. Editar perfil de aluno

### Ator:

* Administrador

### Pré-condições

* O usuário deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário

* O usuário escolhe o aluno desejado e clica no botão de editar perfil
* O usuário insere novos valores para os dados desejados
* O usuário confirma as alterações
* O sistema volta à tela de perfil do aluno, agora atualizado

### Fluxo de eventos secundário

* As atualizações não serão feitas enquanto algum dos dados inseridos for inválido (por formato ou repetição no sistema)

## 14. Editar perfil de colaborador

### Ator:

* Administrador

### Pré-condições

* O usuário deve ter feito “log-in” e obtido autorização do sistema

### Fluxo de eventos primário

* O usuário escolhe o aluno desejado e clica no botão de editar perfil
* O usuário insere novos valores para os dados desejados
* O usuário confirma as alterações
* O sistema volta à tela de perfil do aluno, agora atualizado

### Fluxo de eventos secundário

* As atualizações não serão feitas enquanto algum dos dados inseridos for inválido (por formato ou repetição no sistema)


***


## 15. Diagrama de casos de uso

![Diagrama de casos de uso](https://www.plantuml.com/plantuml/img/XPJ1JiCm38RlUGeVsQ4lC26qQO8JuWPth_NMY3IEx5H80vw71zWZxCL8sx5sAzrEJVn_TduxKHSQKM9TEMEYZOxWXLNv6MKP0cJmgWGhLD8aSu38iEOOkOB22kNHiZT6twqFA5Z1PzgKMF27zLlOe5Co5NlEI-6A84fDndmROp2FB31V5fNrLgEa59a3AhIHa-ngprsuMVs5L-nmpNtEO6zQ4Ew_iYmxYm_MHxKxoRGVo99bdpt0tGeBRFm8O5DfDgtdVSKh53R25JtMKk58VonikXG891lheA09CoFiFqzYjsLiw6LEgWaNSXWFUx7Sf0GX9N_uGJrbEDgq2K-uezHdYLMoEw6cDp2XzprwZhsSb3UhDJgxwwq7EUn3CZIapflhYUCLZy_9b6OZaRtMhgqpxBE3RbavKPDMXg-g7_Je3VsFNOpt6ZIOygqZks6VKJVwl6GdkpKByaNwKVm2)