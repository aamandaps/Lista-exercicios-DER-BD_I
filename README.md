# ╰┈➤  Lista com exercícios de modelagem de Banco de Dados - Visual Paradigm

## Parte 1 - Introdução à Entidades e Atributos

### Exercício 01
####
Para se desenvolver um aplicativo de música se pensou nas seguintes regras:
É necessário armazenar as músicas, com um identificador (ID), seu nome e tempo de duração.
Todas as músicas pertencem a um disco que tem um código, um nome e um ano de
lançamento. As músicas de cada disco são associadas a apenas um cantor ou banda (Caso
exista parceria, é importante se armazenar uma descrição da música que conste a parceria ou
qualquer outro dado relevante). Os cantores/banda, que podem ter diversos discos, com
diversas músicas no sistema, são cadastrados por um código identificador, seu nome e uma
URL com a foto.
O aplicativo deve cadastrar os usuários pelo seu e-mail (único), seu nome, seu telefone (com o
qual se recupera a conta), login e senha. O app tem diversos planos com um identificador, um
nome e um valor. Cada usuário tem apenas um plano.
Um usuário pode criar playlists com diversas músicas e cada playlist tem um ID e um nome.


### Exercício 02
#### 
Uma livraria mantém o cadastro de livros disponíveis para a venda. Para cada livro são
armazenados código, nome, língua e ano em que foi escrito. Para os autores é mantido
igualmente um cadastro que inclui nome, data de nascimento, pais de nascimento e uma
breve nota biográfica.
Cada livro pode ter vários autores e para um mesmo autor podem existir vários livros
cadastrados. Um autor pode estar incluído no cadastro ainda quando não exista um livro seu
para venda.
As editoras são incluídas no cadastro a partir do seu nome, endereço, telefone. Uma editora
pode estar cadastrada mesmo quando não existam livros editados por ela em venda.
Para um mesmo livro podem existir várias edições realizadas por editoras diferentes ou em
anos difrentes . Cada edição tem um código (ISBN) , preço, ano, número de páginas e
quantidade em estoque.
Considere que um livro pode ser cadastrado se existe pelo menos uma edição do mesmo
para venda.


### Exercício 03
####
Uma locadora mantém um cadastro de todos seus usuários com as informações básicas:
RG, nome, endereço, CNH e idade. Todo usuário cadastrado pelo menos realizou uma
locação na empresa.
Cada carro da frota é registrado com vários atributos para sua descrição: número de chassi,
placa, marca, modelo, ano e cor. Quando um usuário aluga um carro são registradas data e
hora de locação.
Os carros da frota são organizados por categorias. Uma categoria é descrita por código, um
nome de categoria (Ex: Primeira classe) , preço da diária da categoria e uma descrição das
características dessa categoria. Todo carro pertence a uma categoria que define suas
características e o preço da diária.


### Exercício 04
####
Uma academia de ginástica deseja manter um controle do seu funcionamento. Os alunos
são organizados em turmas associadas a um tipo específico de atividade. As informações
sobre uma turma são número de alunos, horário da aula, duração da aula, data inicial, data
final e tipo de atividade. Cada turma é orientada por um único instrutor para o qual são
cadastrados RG, nome, data de nascimento, titulação e todos os telefones possíveis para sua
localização. Um instrutor pode orientar várias turmas que podem ser de diferentes
atividades. Os dados cadastrados dos alunos são: código de matricula , data de matrícula,
nome, endereço, telefone, data de nascimento, altura e peso. Um aluno pode estar
matriculado em várias turmas se deseja realizar atividades diferentes e para cada matrícula
é mantido um registro das ausências do aluno. Para cada turma existe um aluno monitor que
auxilia o instrutor da turma, sendo que um aluno pode ser monitor no máximo em uma
turma.


### Exercício 05
####
Um hotel mantém o cadastro de seus clientes com RG, nome, fone e sexo. Os clientes
podem reservar quartos do hotel para uma determinada data e por uma certa quantidade de
dias. Os quartos são cadastrados por número, andar, tipo, descrição e preço. Para os quartos
já ocupados pelos clientes, é mantida a data/hora de entrada e de saída do quarto, isto é,
existe um registro diferenciado de quartos reservados e quartos ocupados. Para um cliente
ficar cadastrado é suficiente que tenha feito uma reserva alguma vez embora não tenha
ocupado efetivamente o quarto.
Os clientes que ocupam um quarto do hotel podem solicitar determinador serviços
que são registrados associados ao quarto ocupado para posterior cobrança. Destes serviços
são armazenados um código, tipo, descrição e valor.
Para cada carro da frota é mantido um histórico dos reparos realizados, indicando dia,
valor, descrição do serviço e oficina que o realizou.

### Exercício 06
Considere as seguintes informações sobre um banco de dados de um centro de pesquisa de
uma universidade:

• Os professores têm um CPF, um nome, uma idade, uma posição e uma especialidade de
pesquisa;

• Os projetos têm um número de projeto, um nome de financiador (por exemplo, CNPQ), uma
data inicial, uma data final e um orçamento;

• Os estudantes de pós-graduação têm um CPF, um nome, uma idade e um programa de pós-
graduação (por exemplo, mestrado ou doutorado);

• Cada projeto é gerenciado por um professor (conhecido como pesquisador principal do
projeto);

• Cada projeto é conduzido por um ou mais professores (conhecidos como copesquisadores);

• Os professores podem gerenciar e/ou trabalhar em múltiplos projetos;

• Cada projeto é conduzido por um ou mais estudantes de pós-graduação (conhecidos como
os assistentes de pesquisa do projeto). Neste caso, cada estudante deve ter um professor para
supervisionar seu trabalho no projeto. Os alunos de pós-graduação podem trabalhar em
múltiplos projetos, e, neste caso, eles terão um supervisor (potencialmente diferente) para
cada projeto;

• Os departamentos têm um número de departamento, um nome e um escritório principal;

• Os departamentos têm um professor (conhecido como chefe do departamento) que o
administra;

• Os professores trabalham em um ou mais departamentos e, para cada departamento em que
trabalham, uma porcentagem de tempo está associada a seu trabalho;

• Os alunos de pós-graduação têm um departamento principal no qual estão conduzindo seu
programa de pós-graduação;

• Cada estudante tem um outro estudante mais experiente (conhecido como conselheiro do
aluno) que o aconselha nos cursos a que deve assistir.

---

## Parte 2 - Generalização e Especialização
### Exercício 01

Num aeroclube, estão inscritos pilotos, instrutores e alunos de pilotagens. Todos inscritos
são sócios e são identificados por um número de matrícula. Além do número de matrícula
os sócios são caracterizados por nome, endereço (logradouro, número, complemento, cep
e cidade). Os pilotos possuem um número de brevê (único). Todos os instrutores são
pilotos com formação adicional de instrutor e, devem ser registrados, o nome do curso
realizado, a instituição onde a formação foi realizada, bem como a data da obtenção do
diploma.
Para os alunos de pilotagem, guarda-se o registro de todas as suas saídas para a
contabilização de horas, necessário para a obtenção do brevê. Para cada saída, que pode
ser feita com instrutores diferentes, registra-se a data, a hora de saída, de chegada, bem
como o instrutor que realizou a saída e seu parecer sobre o voo. A escola só ministra cursos
básicos, portanto, não existem casos de professores que também são alunos de cursos
avançados. Para a emissão do brevê é necessário a comprovação do número mínimo de
horas de voo, bem como a apresentação dos pareceres dos instrutores sobre as
habilidades desenvolvidas a cada aula prática.


### Exercício 02
Um atacadista vende produtos em grande quantidade para seus clientes. Os produtos
estão cadastrados no sistema pelo seu código de barras, seu nome, seu valor unitário e
pela unidade de medida em que é oferecido. Os clientes que compram produtos devem ser
cadastrados pelo seu nome, seus diversos telefones de contato, um ou vários e-mails de
contato, o limite de crédito e um endereço que deve conter o logradouro, o número de
porta, o bairro e a cidade. Como aos finais de semana, o atacadista vende também para
pessoas físicas, além das jurídicas, é importante saber:

*Das pessoas físicas: além dos dados de qualquer cliente, o CPF, o valor máximo para
compra com cartão de crédito, o valor máximo para compra com cartão de débito
(Compras a dinheiro não tem limite).
Das pessoas jurídicas: além dos dados de qualquer cliente, também é necessário
saber seu CNPJ.*

Um cliente pode comprar diversos produtos em ocasiões diferentes, bem como um
produto pode ser comprado por diversos clientes em ocasiões diferentes. Existem
produtos que não podem ser vendidos para pessoas físicas, tendo, portanto, armazenado
um código de venda para pessoa jurídica nesses produtos. Modelar conforme as
informações acima.


### Exercício 03
Uma imobiliária aluga imóveis para clientes. Para ser cliente da imobiliária, é necessário
cadastrar no sistema seu CPF único, seu nome, um e-mail e todos os telefones possíveis
para contato. Os clientes podem ser os proprietários dos imóveis e os locatários. Dos
proprietários, é necessário saber seu endereço para contato, composto por logradouro,
número, cidade e CEP, o código, o número da agência e o número da conta do banco que
recebe os aluguéis. Dos locatários, é necessário saber o número da apólice do seguro
fiança, a renda mensal, a data de ingresso no emprego atual (Mesmo que seja empresa
própria) e um telefone de contato próximo. Um proprietário pode ter diversos imóveis, mas
seu cadastro só ficará no sistema se houver, ao menos, um imóvel seu para locação. Um
locatário pode alugar mais de um imóvel, uma vez que pode alugar um ou mais imóveis
comerciais e imóvel residencial, no entanto, o registro do locatário só fica no sistema se
houver alguma locação sua em vigência. Todo imóvel tem um número identificador único
no sistema, um endereço, composto por logradouro, número, cidade e CEP, o tipo
(comercial ou residencial) e o valor base para locação. Toda locação tem uma data inicial,
um valor acordado entre proprietário e locatário e uma data para revisão do valor (O valor
da locação pode ser aumentado ou reduzido na data de revisão e essa data será estendida).


### Exercício 04 
O sistema a ser modelado será utilizado pelo Sindicato das Agências de Moda e Desfile,
devendo guardar informações sobre as diversas Agências cadastradas no sindicato.

Uma Agência possui armazenado, em seu banco de dados, todos os dados sobre todas
as pessoas com quem tem relação. Entre as pessoas armazenadas estão os
modelos masculinos e femininos, os clientes (fabricantes de roupas, lojistas), e
outras pessoas que simplesmente gostam de moda (pessoas comuns). Sobre
modelos, ficam armazenados dados como nome completo, CPF, endereço, cor dos
olhos, cor da pele, tamanho (altura, coxas, cintura, busto), peso, sexo e RG. Sobre
os Clientes, ficam armazenados nome completo, RG, CPF, endereço, sexo,
informação dizendo se é proprietário de loja ou fábrica, e um código único para sua
identificação. Sobre outras pessoas, ficam guardados o CPF, o endereço, o nome
completo, e um atributo descritivo indicando qual é o seu interesse em desfiles. Os
modelos de uma determinada Agência pertencem a uma única Agência, não
podendo desfilar para outras Agências. Devem ser armazenados todos os Desfiles
organizados por uma determinada Agência, guardando dados, como Nome_Desfile,
a data, o Local, o Estilo_do_Desfile. Para cada Desfile, deseja-se saber quais foram
os modelos que desfilaram, quais foram os clientes que o frequentaram, e quais
pessoas comuns também estiveram presentes, ou seja, que assistiram ao desfile. É
interessante notar que os desfiles dividem-se naturalmente entre Desfiles de Moda-
Verao e Desfiles de Moda-Inverno. E de interesse também guardar informações
sobre o número de pessoas que fequentou um determinado desfile, a duração em
minutos de um determinado desfile e quais foram os patrocinadores de um
determinado desfile.


### Exercício 05

Desenhe um diagrama E-R para uma seguradora de automoveis em que cada cliente possua
um ou mais carros. O cliente fica registrado no sistema pelo seu CNH, seu nome completo, a
categoria do seu CNH, seu endereço de contato (Apenas CEP e numero de Porta). Cada carro,
cadastrado no sistema pela sua placa, marca, modelo, cor e ano, tem associado a ele zero ou
mais acidentes registrados. A seguradora precisa saber se o carro e de passeio ou para uso
profissional. Para carros de uso profissional, e necessario saber o tipo de uso e a quantidade
de horas por dia do carro em trânsito. Os acidentes são definidos no sistema pelo seu tipo,
valor mínimo e valor máximo de cobertura. Cada apólice de seguro, que é definida por um
código, cobre um ou mais carros e tem um ou varios planos de pagamentos de premios
associadas a ela. Os planos de pagamento sao caracterizados por um codigo e um
valor. Cada pagamento de apólice tem uma data de vencimento associada, além da data
em que o pagamento foi recebido. Diversas apólices podem estar registradas com o
mesmo plano de pagamento ou outro plano.

---

## Parte 3 - Domínio, Relação e Tuplas/Registro

### Exercício 01
Um berçario deseja informatizar suas operações. Quando um bebê nasce, algumas
informações são armazenadas sobre ele, tais como: nome, data do nascimento, peso do
nascimento, altura, a mãe deste bebê e o médico que fez seu parto. Para as mães, o
berçário também deseja manter um controle, guardando informações como: nome,
endereço, telefone e data de nascimento. Para os medicos, e importante saber: CRM,
nome, telefone celular e especialidade. Uma mãe pode ter diversos bebês(gêmeos,
trigêmeos, etc.), que serão apenas de uma mãe. Pelo menos um médico participa do parto dos
bebês, mas pode haver a necessidade de vários médicos no parto.

### Exercício 02
Elaborar o diagrama, bem como identificar os atributos de cada entidade e relacionamentos,
para um ambiente empresarial, composto de departamentos, sabendo-se que:
 
   * Cada departamento possui um código, nome, sigla e um chefe;
   * Os chefes de departamento estão divididos em categorias e, para a empresa, é importante saber a data em que foi assumida cada chefia;
   * Os empregados da empresa estão ligados a um departamento e a cada um deles está associado matricula, nome, sexo, telefone, dependentes, data de admissão e cargo;
   * Os empregados são alocados em projetos e a informação data de alocação deve ser mantida;
   * Cada proieto e caracterizado por um numero, nome e horas previstas:

### Exercício 03
Construa o modelo Entidades-Relacionamentos a partir da seguinte descrião do sistema:
Pretende-se criar uma base de dados que permita gerir uma parte da informação de uma
clinica de saúde. Fundamentalmente a base de dados deverá guardar a informação relativa
aos doentes que frequentam a clínica (nome, endereço (Rua, número, cep e
complemento), telefone e numero de beneficiario) e dos medicos que la trabalham
(código, nome, endereço (Rua, número, cep e complemento), contato e especialidade).
Para além disso o sistema deverá registrar as marcações de consultas de cada paciente
para um determinado médico, num dia e hora específicos. No entanto, na clinica um
paciente pode obviamente consultar diferentes medicos para a mesma ou para diferentes
especialidades. O sistema deverá ainda para cada paciente e por especialidade permitir
organizar uma ficha de informacoes que e atualizada sempre que um medico da
especialidade observa esse paciente.

### Exercício 04
O Clube Desportivo SPORT é uma instituição sem fins lucrativos que pretende informatizar
o seu serviço de secretaria. O clube possui nas suas instalações: quatro campos de ténis,
uma piscina, um campo de futebol e um pavilhao. As suas atividades principais são o
ensino das modalidades de ténis, ginástica e natação, além do aluguel dos seus recintos
desportivos.
A secretaria do SPORT regista sempre que se inscreve um novo sócio os seguintes dados:
código de sócio, nome, data de admissão, CPF, data de nascimento, endereço (rua, número
e CEP) e telefone.
Um sócio pode inscrever-se em qualquer modalidade ministrada (ténis, ginástica e
natação) desde que hajam vagas no horário pretendido e pagando por isso uma
determinada mensalidade.
A secretaria aceita ainda marcações para qualquer recinto desportivo desde que o recinto
esteja disponível, sendo o pagamento efetuado em simultâneo com a marcação. Qualquer
pagamento recebido, tem o preenchimento e emissão de um recibo.

---

## Parte 4 - Normalização
### Exercício 01
Empregado {Número Empregado. Nome do Empregado, Número do Departamento, Nome do
Departamento, Número do Gerente, Nome do Gerente, Número do Projeto, Nome do Projeto,
Dia de Início do Projeto. Número de horas trabalhadas no projeto).

### Exercício 02
Ordem_Compra (cod_ordem_compra, dt_emissão, cod_fornecedor, nome_fornecedor,
endereço_fomecedor (logradouro, número, complemento, cidade), cod_material (n vezes),
descrição_material (n vezes), qtd_comprada (n vezes), vl_unitario (n vezes), vl_total_item (n
vezes), vl_total_ordem).

### Exercício 03
Tabela de Notas Fiscais (Num_NF, Série, Data emissão, Cod. Cliente, Nome cliente, Endereço
cliente (Logradouro, número de porta), CPF cliente, Código Mercadoria, Descrição Mercadoria.
Quantidade vendida, Preço de venda. Total da venda da Mercadoria e Total Geral da Nota).
Obs.: Cada nota pode ter mais do que uma mercadoria.

### Exercício 04
Inscrição (Código do Aluno, Nome do Aluno, Telefone para contato, Ano de Admissão, Código
da Disciplina, Nome da Disciplina, Nome do Curso, Data da Matrícula).

### Exercício 05
Paciente (num_paciente, nome_paciente, num_quarto, descrição_quarto, num_cômodos_
quarto, {cód_médico, nome_ médico, fone_ médico}).

   * Considere os termos entre chaves ({}) ou descritos com (n vezes) como multivalorados

> Ex06-Ex08, o restante das questões era sobre modelar, e normalizar formulários e imagens.

***

