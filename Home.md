# Especificação de Casos de Uso

# Rentably

## Introdução
### Propósito
Este documento especifica os casos de uso do sistema Rentably, descrevendo os fluxos de eventos, entradas e saídas de cada caso de uso a ser implementado.

### Público Alvo
Esse documento se destina principalmente aos líderes técnicos e desenvolvedores do projeto.

### Convenções, termos e abreviações
Esta seção explica o conceito de alguns termos importantes que serão mencionados no decorrer deste documento. Estes termos são descritos na tabela a seguir, estando apresentados por ordem alfabética.
Outros termos e abreviações, que sejam padrões do processo, estão descritos no Glossário do ProSCes (acessível a partir da página principal do ProSCes).

**Termos e suas descrições:**

Atores: Alguém ou alguma coisa (ex: máquina, outro sistema), externa à aplicação, que interage de alguma forma com o sistema. 

Casos de Uso: Uma sequência de ações realizadas pelo sistema que resulta num valor observável para um ator específico.

Requisitos funcionais: Requisitos técnicos do software que compõe o sistema, que descrevem ações que o sistema deve estar apto a executar, ou seja, o que o sistema deve fazer.

Requisitos não funcionais: Requisitos técnicos do software que compõe o sistema, que descrevem atributos que o sistema deve possuir ou restrições sob as quais ele deve operar.

### Atores

Proprietário/Usuário: Dono dos imóveis que serão gerenciados no nosso site


## Diagrama de Casos de Uso
![Diaagrama de casos de uso - Rentably](https://lh5.googleusercontent.com/a2zv_DqtCLJSzg_DUcUtkJBPGSFyla-oPsKkyuXD2Mx_oVAQtK_skCcXbjPtjNT74PzgJ1GL4Ztb83mYrALG=w1600-h748)

## Casos de Uso
### [UC 001] Fazer cadastro
Pré-condições: O proprietário precisa ter um email válido e cpf para poder fazer o cadastro

Pós-condições: Proprietário é cadastrado no sistema

Casos de Uso relacionados: [UC 002], [UC 010]

**Fluxo de eventos principal**

1. O caso de uso começa quando o ator abre o site.
2. O ator toca em “Criar conta”.
3. O sistema exibe campos de entrada para CPF, senha e confirmação de senha.
4. O ator preenche os campos de CPF e senha e toca em “Cadastrar”.
5. O sistema valida o cpf e senha criada. [FE01], [FE02]
6. O sistema mostra campo de entrada pedindo um email de contato.
7. O usuário digita seu email no campo e aperta em “Enviar email”.  [FA01]
8. O sistema manda um código para o email informado e mostra um campo para digitar o código.
9. O usuário digita o código recebido por email no campo e aperta em “Validar email”. [FE03]
10. O sistema cadastra o novo usuário.

**Fluxos Alternativos**

FA01 - O usuário cancela o procedimento

1. O usuário cancela a ação.
2. O sistema retorna para a tela anterior.
3. O caso de uso é encerrado.

**Fluxos de Exceção**

FE01 - CPF inválido

1. O sistema informa que a senha inserida está incorreta.
2. A aplicação retorna à tela de inserção de dados.

FE02 - Senhas diferentes

1. O sistema informa que as senhas não correspondem.
2. A aplicação retorna à tela de inserção de dados.

FE03 - Código inválido

1. O sistema informa que o código não corresponde com o que foi enviado por email.
2. A aplicação retorna à tela de inserção de código.

### [UC 002] Entrar na conta

Pré-condições: O proprietário precisa ser cadastrado no sistema
Pós-condições: O proprietário entra na conta
Casos de Uso relacionados: [UC 003] 

**Fluxo de eventos principal**

1. O caso de uso começa quando o ator abre o site.
2. O sistema exibe a tela inicial do aplicativo sem estar logado, com campos de entrada para CPF e senha.
3. O ator digita o seu CPF e sua senha. [FA01]
4. O ator toca em “Entrar”.
5. O sistema autentica o autor. [FE 01],[FE02]

**Fluxos Alternativos**

FA01 - O usuário esqueceu a senha

1. Logo após digitar o CPF, o ator seleciona a opção para alterar a senha.
2. O sistema envia um e-mail ao ator para trocar a senha.
3. O ator abre o e-mail e redefine sua senha.
4. O fluxo principal é recomeçado.

**Fluxos de Exceção**

FE01 - Preenchimento incorreto da senha

1. O sistema informa que a senha inserida está incorreta.
2. A aplicação retorna à tela de inserção de dados.

FE02 - CPF não cadastrado/inválido

1. O sistema informa que o CPF inserido não é válido ou não está cadastrado.
2. A aplicação retorna à tela de inserção de dados.

### [UC 003] Cadastrar imóvel

Pré-condições: Proprietário precisa estar logado na conta e ter as informações necessárias para preencher todos os requisitos que o site irá solicitar

Pós-condições: Imóvel cadastrado

Casos de Uso relacionados: [UC 004], [UC 005], [UC 007], [UC 008], [UC 009]

**Fluxo de eventos principal**

1. O usuário preenche o formulário de cadastro de imóveis e clica no botão ‘Salvar’. [FA01]
2. O Sistema valida os campos. [FE01]
3. O Sistema cadastra o imóvel.

**Fluxos Alternativos**

FA01 - O usuário cancela o procedimento

1. O usuário cancela a ação.
2. O sistema retorna para a tela anterior.
3. O caso de uso é encerrado.

**Fluxos de Exceção**

FA01 - Dados inválidos

1. Campos com dados inválidos são destacados de vermelho.
2. O fluxo principal é recomeçado.

## [UC 004] Editar imóvel

Pré-condições: O imóvel precisa estar cadastrado

Pós-condições: Imóvel editado

**Fluxo de eventos principal**

1. O usuário clica em um imóvel da lista.
2. O sistema direciona para a tela com as informações do imóvel, inicialmente com os campos desabilitados.
3. O usuário clica no botão ‘Editar’.
4. Os campos vão ser habilitados pelo sistema.
5. O usuário faz as mudanças que achar necessário. [FA01]
6. O usuário aperta em ‘Salvar alterações’.
7. O sistema valida os novos dados e salva as alterações.[FE01]

**Fluxos Alternativos**

FA01 - O usuário cancela o procedimento

1. O usuário cancela a ação.
2. O sistema retorna para o estado anterior.
3. O caso de uso é encerrado.

**Fluxos de Exceção**

FA01 - Dados inválidos

1. Campos com dados inválidos são destacados de vermelho.
1. O fluxo principal(5-7) é recomeçado.

## [UC 005] Excluir imóvel

Pré-condições: O imóvel precisa estar cadastrado

Pós-condições: Imóvel excluído

**Fluxo de eventos principal**

1. O usuário clica em um imóvel da lista.
2. O sistema direciona para a tela com as informações do imóvel.
3. O usuário clica no botão ‘Excluir’.
4. O sistema pede confirmação de exclusão.[FA01]
5. O usuário confirma.
6. O sistema exclui o imóvel.

**Fluxos Alternativos**

FA01 - O usuário cancela o procedimento

1. O usuário cancela a ação.
2. O sistema retorna para tela anterior.
3. Caso de uso é encerrado.

## [UC 006] Pesquisar imóvel

Pré-condições: O imóvel precisa estar cadastrado

Pós-condições: Usuário obtém imóvel relacionado à pesquisa

**Fluxo de eventos principal**

1. Usuário pesquisa imóvel por: endereço, nome do inquilino, nº celpe, nº compesa, nº prefeitura…
2. Sistema retorna imóvel correspondente ao que foi pesquisado. [FE01]

**Fluxos de Exceção**

FE01 - Imóvel não encontrado

1. O sistema informa que não há imóvel correspondente à pesquisa feita.
2. Caso de uso encerrado.

## [UC 007] Baixar CSV

Pré-condições: Precisa ter algum imóvel cadastrado

Pós-condições: Download do CSV

**Fluxo de eventos principal**

1. O usuário clica no botão com o ícone CSV. 
2. O sistema organiza os dados em CSV.[FE01]
3. O sistema inicia o download.

**Fluxos de Exceção**

FE01 - Nenhum imóvel cadastrado

1. Sistema avisa que não há dados registrados.
2. Caso de uso encerrado.

## [UC 008] Ver gráficos

Pré-condições: Precisa estar logado na conta

Pós-condições: Usuário tem acesso aos gráficos

**Fluxo de eventos principal**

1. O usuário clica no botão com o ícone de gráfico. 
2. O sistema direciona usuário para o dashboard.[FE01]

**Fluxos de Exceção**

FE01 - Nenhum imóvel cadastrado

1. Sistema avisa que não há dados registrados.
2. Caso de uso encerrado.

## [UC 009] Cobrança via email

Pré-condições: Precisa ter cadastrado imóvel

Pós-condições: Sistema manda cobrança de pagamento

**Fluxo de eventos principal**

1. O sistema monitora as datas de pagamento registradas nos cadastros de imóveis.
2. Na data de pagamento de cada imóvel o sistema manda um email para o inquilino relacionado, cobrando o pagamento.

## [UC 010] Notificação semanal

Pré-condições: Precisa ser usuário Rentably

Pós-condições: Sistema manda, semanalmente, relatório sobre inadimplência

**Fluxo de eventos principal**

1. Toda segunda o sistema manda relatório listando inadimplências para o email do usuário. [FE01]

**Fluxos de Exceção**

FE01 - Nenhum imóvel cadastrado

1. O sistema manda email para o usuário solicitando o cadastro de imóveis no Rentably.
2. Caso de uso encerrado.
