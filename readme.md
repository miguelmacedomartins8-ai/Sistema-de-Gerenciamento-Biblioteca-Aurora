**Descrição da Biblioteca Aurora**
A Biblioteca Aurora é uma instituição de grande porte, composta por diversas unidades distribuídas estrategicamente em diferentes regiões do Brasil, atendendo um público vasto e diversificado. Cada unidade possui autonomia parcial de operação, mas todas compartilham o compromisso de oferecer acesso eficiente e organizado a um acervo amplo, formado por livros, materiais especiais e coleções temáticas.
Com o passar dos anos, a rápida expansão da instituição e o crescente número de usuários evidenciaram limitações nos métodos tradicionais de gestão adotados pelas unidades. Muitos processos eram realizados de maneira manual ou sem padronização, resultando em sérios desafios de organização e de confiabilidade das informações. A ausência de uma base de dados centralizada e integrada entre as unidades comprometeu o desempenho operacional e a capacidade de análise administrativa.

**Principais problemas identificados**

Inconsistência e duplicidade de dados:
Diversos cadastros de usuários apresentavam divergências ou repetição entre unidades, dificultando o gerenciamento de perfis únicos e históricos completos.

***Fragmentação das informações:***
Cada unidade registrava empréstimos, devoluções e reservas de maneira independente, impossibilitando uma visão global do sistema de empréstimos.

***Dificuldade na localização e rastreamento do acervo:***
Itens transferidos entre unidades não eram atualizados em tempo real, gerando perda temporária de materiais, desencontro de informações e registros imprecisos.

***Ausência de relatórios padronizados e consolidados:***
A falta de integração entre os dados impossibilitava a geração de métricas confiáveis sobre uso do acervo, níveis de demanda, taxas de circulação e indicadores de desempenho.

***Processos internos dependentes de registros manuais:***
Empréstimos e devoluções muitas vezes eram anotados em planilhas ou formulários, o que aumentava o risco de erros e retrabalho.

***Baixa eficiência administrativa:***
A inexistência de uma estrutura unificada dificultava auditorias internas, controles estatísticos e o desenvolvimento de políticas institucionais baseadas em dados consistentes.

**Necessidade institucional**

Diante desse cenário, tornou-se evidente a necessidade de implementar uma solução tecnológica capaz de:

Centralizar e integrar os dados de todas as unidades em um único sistema;

Padronizar processos internos, reduzindo divergências operacionais;

Garantir integridade, segurança e disponibilidade das informações;

Proporcionar acesso eficiente aos dados, permitindo consultas rápidas e atualizadas;

Reduzir erros humanos e otimizar o fluxo de trabalho;

Apoiar decisões estratégicas por meio de relatórios e indicadores fidedignos.

**Solução proposta**

Para atender essas demandas, desenvolveu-se um projeto completo de modelagem e implementação de um banco de dados relacional, estruturado para suportar as operações essenciais da Biblioteca Aurora. O projeto inclui:

Modelagem Conceitual (DER), representando entidades, atributos e relacionamentos;

Modelagem Lógica, definindo tabelas, chaves primárias, estrangeiras;

Modelagem Física, implementada em scripts SQL;

Estruturação no PostgreSQL, por meio da plataforma Supabase, utilizada como ambiente de hospedagem e gerenciamento do DBMS.

A solução promove a unificação e o controle centralizado das informações relacionadas a usuários, acervo, empréstimos, devoluções, reservas e movimentações de materiais entre unidades. Com isso, a Biblioteca Aurora passa a contar com um sistema capaz de elevar significativamente a precisão dos dados, a eficiência operacional e a qualidade dos serviços prestados ao público.


**Modelagem Conceitual**

A modelagem conceitual constitui a primeira etapa fundamental do desenvolvimento de um banco de dados. Nessa fase, busca-se compreender e representar, de forma abstrata e independente de tecnologia, como os dados relevantes da organização se relacionam. Essa etapa é essencial porque:

• permite identificar claramente as entidades envolvidas no cenário real (usuários, livros, funcionários, contas, etc.);

• define relacionamentos e cardinalidades, garantindo que os requisitos do sistema sejam fielmente representados;

• evita erros estruturais nas etapas posteriores, pois serve como base para a modelagem lógica e física;

• auxilia na padronização e documentação do funcionamento do sistema, facilitando comunicação entre desenvolvedores, analistas e stakeholders.

No caso da Biblioteca Aurora, a modelagem conceitual foi crucial para representar a complexidade das operações da instituição, que envolve múltiplas unidades no Brasil, grande volume de usuários e alto fluxo de empréstimos. O DER elaborado assegura que todas as interações e dependências entre os elementos centrais do sistema estejam corretamente mapeadas antes da implementação.

![Modelagem Conceitual](DIAGRAMA-DER.png)

***Estrutura da Modelagem Conceitual***

O diagrama apresenta as seguintes entidades, atributos e relacionamentos, representando de forma clara a organização dos dados da Biblioteca Aurora.

***Entidades e Atributos:***

1. **Usuário**
Atributos:

• id_usuário

• nome_usuário

• data_nasc

• cpf_usuário

• sexo_usuário

• endereço_usuário (atributo composto: rua, bairro, cidade, número)

2. **Conta**
Atributos:

• id_conta

• tipo_conta

• status_conta

• cep

• email

3. **Funcionário**
Atributos:

• id_funcionário

• nome_funcionário

• cpf_funcionário

• data_nasc_funcionário

• cargo_funcionário

• endereço_funcionário (composto: rua, bairro, cidade, número)

• telefone_funcionário (multivalorado)

4. **Livro**
Atributos:

• id_livro

• título

• editora

• tipo_livro

• quantidade_livro

5. **Autor**
Atributos:

• id_autor

• nome_autor

• data_nasc_autor

• nacionalidade

6.  **Empréstimo**
Atributos:

• id_empréstimo

• data_retirada

• data_devolução

• status_empréstimo

• dias_atraso

**Relacionamentos**

• Usuário — Conta: 1:1.

• Usuário — Empréstimo: 1:N.

• Funcionário — Empréstimo: 1:N.

• Livro — Empréstimo: 1:N.

• Livro — Autor: N:N.

**Modelagem Lógica**

A modelagem lógica representa a segunda etapa do desenvolvimento do banco de dados da Biblioteca Aurora. Após a criação da modelagem conceitual (DER), cujo objetivo é capturar entidades e relacionamentos de forma abstrata, o modelo lógico transforma essa visão em uma estrutura formal compatível com os requisitos de um SGBD relacional.
Nessa fase, definem-se as tabelas, os tipos de dados, as chaves primárias, as chaves estrangeiras e as cardinalidades, garantindo que o banco de dados seja consistente, íntegro e implementável.

O modelo lógico é essencial porque:

• Traduz o entendimento conceitual para um formato técnico aplicável.

• Serve de blueprint para a modelagem física e criação efetiva das tabelas no SGBD.

• Garante que as regras de integridade e relacionamentos sejam respeitadas.

• Evita ambiguidades e redundâncias antes da implementação final.

![Modelo Lógico](MODELO-LÓGICO.png)

***Tabelas e Chaves***

1. Tabela: **usuario**

• id_usuario (PK)

• nome_usuario (VARCHAR(100))

• sexo_usuario (VARCHAR(50))

• cpf_usuario (CHAR(11))

• ata_nasc (DATE)

2. Tabela: **conta**

• id_conta (PK)

• email (VARCHAR(100))

• cep (CHAR(8))

• tipo_conta (VARCHAR(30))

• status_conta (VARCHAR(30))

• id_usuario (FK)

3. Tabela: **endereco_usuario**

• id_endereco_usuario (PK)

• cidade (VARCHAR(100))

• bairro (VARCHAR(100))

• rua (VARCHAR(100))

• numero (VARCHAR(30))

• id_usuario (FK)

4. Tabela: **funcionario**

• id_funcionario (PK)

• nome_funcionario (VARCHAR(100))

• cargo_funcionario (VARCHAR(50))

• telefone_funcionario (VARCHAR(12))

• cpf_funcionario (CHAR(11))

• data_nasc_funcionario (DATE)

5. Tabela: **endereco_funcionario**

• id_endereco_funcionario (PK)

• cidade (VARCHAR(100))

• bairro (VARCHAR(100))

• rua (VARCHAR(100))

• numero (VARCHAR(30))

• id_funcionario (FK)

6. Tabela: **livro**

• id_livro (PK)

• id_livro (PK)

• tipo_livro (VARCHAR(100))

• editora (VARCHAR(50))

• quantidade_livro (INT)

7. Tabela: **autor**

• id_autor (PK)

• nome_autor (VARCHAR(100))

• nacionalidade (VARCHAR(50))

• data_nasc_autor (DATE)

8. Tabela: **autor_livro** (tabela associativa)

• id_livro (FK)

• id_autor (FK)

9. Tabela: **emprestimo**

• id_emprestimo (PK)

• status_emprestimo (VARCHAR(30))

• data_retirada (DATE)

• data_devolucao (DATE)

• id_usuario (FK)

• id_funcionario (FK)

• id_livro (FK)

**Modelagem Física**

A modelagem física representa a etapa em que a estrutura lógica do banco de dados é transformada em comandos SQL concretos, prontos para execução no SGBD. É nesta fase que se definem tipos de dados, restrições, chaves primárias e estrangeiras, além de regras de integridade que garantem a consistência e confiabilidade das operações.
Para o projeto da Biblioteca Aurora, essa etapa foi essencial para assegurar que o banco pudesse lidar com operações reais, como empréstimos, cadastro de livros, gerenciamento de usuários e controle dos funcionários distribuídos pelas diversas unidades da instituição.

***Estrutura do Modelo Físico***

1. **usuario**

Tabela responsável por armazenar dados essenciais dos usuários da biblioteca.
Inclui controle de unicidade para CPF e chave primária gerada automaticamente (SERIAL).

CREATE TABLE usuario (
    id_usuario SERIAL PRIMARY KEY,
    nome_usuario VARCHAR(100) NOT NULL,
    sexo_usuario VARCHAR(30),
    cpf_usuario CHAR(11) UNIQUE NOT NULL, 
    data_nasc DATE
);


2. **funcionario**

Armazena dados dos colaboradores responsáveis por registrar empréstimos.
CPF é único e a tabela possui chave primária sequencial.

create table funcionario (
    id_funcionario SERIAL primary key,
    nome_funcionario varchar(100) not null,
    cargo_funcionario varchar(50),
    telefone_funcionario varchar(12),
    cpf_funcionario char(11) unique not null,
    data_nasc_funcionario date
);


3. **conta**

Tabela que registra informações adicionais de acesso de cada usuário.
Contém chave estrangeira referenciando usuario com exclusão em cascata, garantindo integridade.

CREATE TABLE conta (
    id_conta SERIAL PRIMARY KEY,
    email VARCHAR(100) UNIQUE NOT NULL,
    cep CHAR(8),
    tipo_conta VARCHAR(30),
    status_conta VARCHAR(30),
    id_usuario INT NOT NULL,
    CONSTRAINT fk_conta_usuario
        FOREIGN KEY (id_usuario) 
        REFERENCES usuario (id_usuario) 
        ON DELETE CASCADE
);


4. **endereco_usuario**

Armazena os endereços dos usuários.
Cada endereço pertence a um único usuário. Exclusão em cascata mantém coerência.

CREATE TABLE endereco_usuario (
    id_endereco_usuario SERIAL PRIMARY KEY,
    cidade VARCHAR(100) NOT NULL,
    bairro VARCHAR(100),
    rua VARCHAR(100),
    numero VARCHAR(30),
    id_usuario INT NOT NULL,
    CONSTRAINT fk_endereco_usuario
        FOREIGN KEY (id_usuario) 
        REFERENCES usuario (id_usuario)
        ON DELETE CASCADE
);


5. **endereco_funcionario**

Armazena os endereços dos funcionários, com lógica idêntica ao endereço de usuários.

CREATE TABLE endereco_funcionario (
    id_endereco_funcionario SERIAL PRIMARY KEY,
    cidade VARCHAR(100) NOT NULL,
    bairro VARCHAR(100),
    rua VARCHAR(100),
    numero VARCHAR(30),
    id_funcionario INT NOT NULL,
    CONSTRAINT fk_endereco_funcionario
        FOREIGN KEY (id_funcionario) 
        REFERENCES funcionario (id_funcionario)
        ON DELETE CASCADE
);


6. **livro**

Tabela destinada ao acervo da biblioteca.
Inclui título, tipo, editora e quantidade de exemplares.

CREATE TABLE livro (
    id_livro SERIAL PRIMARY KEY,
    titulo VARCHAR(100) NOT NULL,
    tipo_livro VARCHAR(30),
    editora VARCHAR(50),
    quantidade_livro INT NOT NULL CHECK (quantidade_livro >= 0) 
);


7. **autor**

Armazena os dados dos autores cadastrados no sistema.

CREATE TABLE autor (
    id_autor SERIAL PRIMARY KEY,
    nome_autor VARCHAR(100) NOT NULL,
    nacionalidade VARCHAR(80),
    data_nasc_autor DATE
);


8. autor_livro

Tabela associativa que materializa o relacionamento N:N entre livro e autor.
Possui chave primária composta e elimina automaticamente vínculos caso um autor ou livro seja removido.

CREATE TABLE autor_livro (
    id_livro INT NOT NULL,
    id_autor INT NOT NULL,
    PRIMARY KEY (id_livro, id_autor),
    CONSTRAINT fk_autorlivro_livro
        FOREIGN KEY (id_livro) 
        REFERENCES livro (id_livro)
        ON DELETE CASCADE,
    CONSTRAINT fk_autorlivro_autor
        FOREIGN KEY (id_autor) 
        REFERENCES autor (id_autor)
        ON DELETE CASCADE
);


9. emprestimo

Responsável pelo registro completo das operações de empréstimo.
Possui vínculos obrigatórios com usuário, funcionário e livro.
As regras ON DELETE RESTRICT impedem a remoção de registros essenciais enquanto houver empréstimos associados, protegendo a integridade histórica.

CREATE TABLE emprestimo (
    id_emprestimo SERIAL PRIMARY KEY,
    status_emprestimo VARCHAR(30) NOT NULL, -- Ex: 'Ativo', 'Devolvido', 'Atrasado'
    data_retirada DATE NOT NULL,
    data_devolucao DATE,
    id_usuario INT NOT NULL,
    id_funcionario INT NOT NULL,
    id_livro INT NOT NULL,
    
    CONSTRAINT fk_emprestimo_usuario
        FOREIGN KEY (id_usuario) 
        REFERENCES usuario (id_usuario)
        ON DELETE RESTRICT, -- Não deleta o usuário se houver empréstimos
    CONSTRAINT fk_emprestimo_funcionario
        FOREIGN KEY (id_funcionario) 
        REFERENCES funcionario (id_funcionario)
        ON DELETE RESTRICT, -- Não deleta o funcionário se houver empréstimos
    CONSTRAINT fk_emprestimo_livro
        FOREIGN KEY (id_livro) 
        REFERENCES livro (id_livro)
        ON DELETE RESTRICT -- Não deleta o livro se houver empréstimos ativos
);

**Inserção de Dados**

A etapa de inserção de dados é fundamental para validar a modelagem proposta e garantir que o banco de dados esteja apto a operar em cenários reais. Por meio dos comandos INSERT, é possível simular o funcionamento cotidiano do sistema, permitindo testar consultas, relacionamentos, integridade referencial, restrições e regras de negócios.

No caso do projeto Biblioteca Aurora, foi necessário cadastrar uma grande quantidade de registros em diversas tabelas — incluindo usuários, livros, contas, autores, endereços e empréstimos. Esse processo foi essencial para verificar o comportamento do banco em condições mais próximas de um ambiente produtivo, identificando eventuais inconsistências e assegurando que todas as tabelas e relacionamentos funcionassem conforme esperado.

Devido ao volume elevado de dados cadastrados, o processo envolveu centenas de comandos de inserção distribuídos ao longo do desenvolvimento. Alguns desses comandos acabaram sendo sobrescritos ou se perderam entre diferentes versões de arquivo SQL. Por esse motivo, não é possível apresentar nesta documentação todos os inserts utilizados durante a construção do banco.
Ainda assim, para fins de registro e demonstração, segue abaixo um trecho contendo uma amostra de 100 comandos INSERT utilizados na tabela conta. Esses comandos foram executados considerando que os usuários de ID 1 a 100 já estavam previamente cadastrados, respeitando assim as referências da chave estrangeira id_usuario.

BEGIN TRANSACTION;
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('joaoferreira1@biblioteca.com', '10000000', 'Padrão', 'Ativa', 1);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('mariadasilva2@biblioteca.com', '75000000', 'Premium', 'Ativa', 2);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('carlosrodrigues3@biblioteca.com', '33000000', 'Estudante', 'Ativa', 3);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('anamatos4@biblioteca.com', '21000000', 'Padrão', 'Suspensa', 4);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('pedrocosta5@biblioteca.com', '45000000', 'Premium', 'Ativa', 5);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('lauragomes6@biblioteca.com', '50000000', 'Básico', 'Ativa', 6);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('rafaelsantos7@biblioteca.com', '68000000', 'Padrão', 'Ativa', 7);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('brunolima8@biblioteca.com', '11000000', 'Estudante', 'Ativa', 8);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('juliaoliveira9@biblioteca.com', '78000000', 'Premium', 'Ativa', 9);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('ricardocosta10@biblioteca.com', '90000000', 'Padrão', 'Bloqueada', 10);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('isabelasantos11@biblioteca.com', '35000000', 'Básico', 'Ativa', 11);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('felipealmeida12@biblioteca.com', '22000000', 'Premium', 'Ativa', 12);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('patriciamartins13@biblioteca.com', '41000000', 'Padrão', 'Ativa', 13);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('guilhermefreitas14@biblioteca.com', '55000000', 'Estudante', 'Suspensa', 14);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('tatianacarvalho15@biblioteca.com', '69000000', 'Padrão', 'Ativa', 15);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('marcelosilva16@biblioteca.com', '12000000', 'Básico', 'Ativa', 16);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('vanessarodrigues17@biblioteca.com', '77000000', 'Premium', 'Ativa', 17);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('henriqueoliveira18@biblioteca.com', '34000000', 'Padrão', 'Ativa', 18);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('camilaleite19@biblioteca.com', '23000000', 'Estudante', 'Ativa', 19);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('diegoferreira20@biblioteca.com', '46000000', 'Premium', 'Bloqueada', 20);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('amandagomes21@biblioteca.com', '51000000', 'Padrão', 'Ativa', 21);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('gabrielalmeida22@biblioteca.com', '67000000', 'Básico', 'Ativa', 22);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('elisasouza23@biblioteca.com', '13000000', 'Premium', 'Ativa', 23);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('lucasmartins24@biblioteca.com', '79000000', 'Padrão', 'Suspensa', 24);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('monicacarvalho25@biblioteca.com', '36000000', 'Estudante', 'Ativa', 25);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('vitorlima26@biblioteca.com', '24000000', 'Premium', 'Ativa', 26);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('sofiasantos27@biblioteca.com', '47000000', 'Padrão', 'Ativa', 27);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('arthurferreira28@biblioteca.com', '52000000', 'Básico', 'Ativa', 28);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('dianarodrigues29@biblioteca.com', '66000000', 'Premium', 'Ativa', 29);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('eduardooliveira30@biblioteca.com', '14000000', 'Padrão', 'Bloqueada', 30);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('fernandamendes31@biblioteca.com', '71000000', 'Estudante', 'Ativa', 31);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('guilhermepereira32@biblioteca.com', '37000000', 'Premium', 'Ativa', 32);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('helenasilva33@biblioteca.com', '25000000', 'Padrão', 'Ativa', 33);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('igorcosta34@biblioteca.com', '48000000', 'Básico', 'Suspensa', 34);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('janainalima35@biblioteca.com', '53000000', 'Premium', 'Ativa', 35);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('kaioalmeida36@biblioteca.com', '65000000', 'Padrão', 'Ativa', 36);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('laramartins37@biblioteca.com', '15000000', 'Estudante', 'Ativa', 37);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('marcosrodrigues38@biblioteca.com', '72000000', 'Premium', 'Ativa', 38);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('nataliacosta39@biblioteca.com', '38000000', 'Padrão', 'Ativa', 39);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('otaviocavalcante40@biblioteca.com', '26000000', 'Básico', 'Bloqueada', 40);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('paulasouza41@biblioteca.com', '49000000', 'Premium', 'Ativa', 41);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('queirozmartins42@biblioteca.com', '54000000', 'Padrão', 'Ativa', 42);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('renatagoncalves43@biblioteca.com', '64000000', 'Estudante', 'Ativa', 43);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('samuelmendes44@biblioteca.com', '16000000', 'Premium', 'Suspensa', 44);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('talitaferreira45@biblioteca.com', '73000000', 'Padrão', 'Ativa', 45);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('ulissesalves46@biblioteca.com', '39000000', 'Básico', 'Ativa', 46);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('valeriagama47@biblioteca.com', '27000000', 'Premium', 'Ativa', 47);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('wagnerrocha48@biblioteca.com', '40000000', 'Padrão', 'Ativa', 48);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('xaviersantos49@biblioteca.com', '56000000', 'Estudante', 'Ativa', 49);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('yasminlima50@biblioteca.com', '63000000', 'Premium', 'Bloqueada', 50);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('zeusoliveira51@biblioteca.com', '17000000', 'Padrão', 'Ativa', 51);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('antoniogomes52@biblioteca.com', '74000000', 'Básico', 'Ativa', 52);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('beatrizcarvalho53@biblioteca.com', '30000000', 'Premium', 'Ativa', 53);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('claudiosilva54@biblioteca.com', '28000000', 'Padrão', 'Suspensa', 54);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('deboralima55@biblioteca.com', '43000000', 'Estudante', 'Ativa', 55);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('emersonsantos56@biblioteca.com', '57000000', 'Premium', 'Ativa', 56);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('fernandacosta57@biblioteca.com', '62000000', 'Padrão', 'Ativa', 57);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('gustavomartins58@biblioteca.com', '18000000', 'Básico', 'Ativa', 58);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('helenaalmeida59@biblioteca.com', '75000000', 'Premium', 'Ativa', 59);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('juniormendes60@biblioteca.com', '31000000', 'Padrão', 'Bloqueada', 60);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('karinarocha61@biblioteca.com', '29000000', 'Estudante', 'Ativa', 61);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('leandrosouza62@biblioteca.com', '44000000', 'Premium', 'Ativa', 62);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('marianaferreira63@biblioteca.com', '58000000', 'Padrão', 'Ativa', 63);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('nicolasgoncalves64@biblioteca.com', '61000000', 'Básico', 'Suspensa', 64);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('oliviasantos65@biblioteca.com', '19000000', 'Premium', 'Ativa', 65);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('paulooliveira66@biblioteca.com', '76000000', 'Padrão', 'Ativa', 66);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('quintanalima67@biblioteca.com', '32000000', 'Estudante', 'Ativa', 67);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('rodriguesalves68@biblioteca.com', '20000000', 'Premium', 'Ativa', 68);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('sabrinacosta69@biblioteca.com', '45000000', 'Padrão', 'Ativa', 69);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('thiagomartins70@biblioteca.com', '59000000', 'Básico', 'Bloqueada', 70);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('ursulaleite71@biblioteca.com', '60000000', 'Premium', 'Ativa', 71);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('victorferreira72@biblioteca.com', '11000000', 'Padrão', 'Ativa', 72);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('wanessasilva73@biblioteca.com', '77000000', 'Estudante', 'Ativa', 73);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('xeniaalmeida74@biblioteca.com', '33000000', 'Premium', 'Suspensa', 74);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('yurirocha75@biblioteca.com', '22000000', 'Padrão', 'Ativa', 75);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('zairacosta76@biblioteca.com', '46000000', 'Básico', 'Ativa', 76);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('alanamartins77@biblioteca.com', '50000000', 'Premium', 'Ativa', 77);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('brunalima78@biblioteca.com', '67000000', 'Padrão', 'Ativa', 78);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('clebersouza79@biblioteca.com', '12000000', 'Estudante', 'Ativa', 79);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('daviribeiro80@biblioteca.com', '78000000', 'Premium', 'Bloqueada', 80);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('eloiragomes81@biblioteca.com', '34000000', 'Padrão', 'Ativa', 81);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('fabriciomendes82@biblioteca.com', '23000000', 'Básico', 'Ativa', 82);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('geovanacarvalho83@biblioteca.com', '47000000', 'Premium', 'Ativa', 83);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('hugomartins84@biblioteca.com', '51000000', 'Padrão', 'Suspensa', 84);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('iagocosta85@biblioteca.com', '66000000', 'Estudante', 'Ativa', 85);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('jessicaferreira86@biblioteca.com', '13000000', 'Premium', 'Ativa', 86);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('kauanoliveira87@biblioteca.com', '79000000', 'Padrão', 'Ativa', 87);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('luizaalmeida88@biblioteca.com', '35000000', 'Básico', 'Ativa', 88);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('matheusrodrigues89@biblioteca.com', '24000000', 'Premium', 'Ativa', 89);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('nicolelima90@biblioteca.com', '48000000', 'Padrão', 'Bloqueada', 90);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('otaviosantos91@biblioteca.com', '52000000', 'Estudante', 'Ativa', 91);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('priscilamendes92@biblioteca.com', '65000000', 'Premium', 'Ativa', 92);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('quemuelferreira93@biblioteca.com', '14000000', 'Padrão', 'Ativa', 93);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('raissagomes94@biblioteca.com', '71000000', 'Básico', 'Suspensa', 94);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('sergiomartins95@biblioteca.com', '36000000', 'Premium', 'Ativa', 95);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('tamirescarvalho96@biblioteca.com', '25000000', 'Padrão', 'Ativa', 96);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('ulyssesrocha97@biblioteca.com', '49000000', 'Estudante', 'Ativa', 97);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('vivianlima98@biblioteca.com', '53000000', 'Premium', 'Ativa', 98);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('washingtoncosta99@biblioteca.com', '64000000', 'Padrão', 'Ativa', 99);
INSERT INTO conta (email, cep, tipo_conta, status_conta, id_usuario) VALUES ('xeniasantos100@biblioteca.com', '15000000', 'Básico', 'Bloqueada', 100);
COMMIT;


**Operações CRUD**

As operações CRUD (Create, Read, Update e Delete) representam o conjunto essencial de ações necessárias para manipulação de dados em um Sistema de Gerenciamento de Banco de Dados. No projeto da Biblioteca Aurora, a implementação do CRUD foi fundamental para validar o funcionamento do banco, garantindo que as tabelas, chaves estrangeiras e regras de integridade atuassem adequadamente em um cenário real.

A realização dessas operações permite:

• Criar registros e verificar se o banco aceita novos dados conforme as regras definidas.

• Consultar dados para testar junções, relacionamentos e retornos esperados.

• Atualizar informações já existentes sem comprometer a integridade.

• Excluir registros respeitando vínculos referenciais, especialmente em tabelas sensíveis como empréstimos, usuários e autores.

Assim, o CRUD é indispensável para testar tanto a estrutura física do banco quanto o comportamento das regras de negócios incorporadas às tabelas.

***Prints CRUD***

![Insert](CRUD/INSERT.png)

![Read](CRUD/READ.png)

![Update](CRUD/UPDATE(atrasado).png)
![Update](CRUD/UPDATE.png)
![Update](CRUD/UPDATE(devolvido).png)

![Update](CRUD/DELETE.png)

**Relatórios do Banco de Dados**

A seguir, são apresentados dez relatórios desenvolvidos para demonstrar o funcionamento do banco de dados da Biblioteca Aurora. Esses relatórios foram utilizados para validar consultas, relacionamentos, integridade dos dados e regras de negócio implementadas no modelo físico.

***Prints-Relatórios***

![Relatório-1](RELATORIO/relatorio%201.png)

![Relatório-2](RELATORIO/relatorio%202.png)

![Relatório-3](RELATORIO/relatorio%203.png)

![Relatório-4](RELATORIO/relatorio%204.png)

![Relatório-5](RELATORIO/relatorio%205.png)

![Relatório-6](RELATORIO/relatorio%206.png)

![Relatório-7](RELATORIO/relatorio%207.png)

![Relatório-8](RELATORIO/relatorio%208.png)

![Relatório-9](RELATORIO/relatorio%209.png)

![Relatório-10](RELATORIO/relatorio%2010.png)

**Conclusão**

O desenvolvimento do banco de dados da Biblioteca Aurora permitiu estruturar de forma consistente e organizada todas as informações essenciais para o gerenciamento de uma rede bibliotecária de grande porte. A construção das etapas de modelagem — conceitual, lógica e física — assegurou a definição clara das entidades, relacionamentos e regras de integridade, criando uma base sólida para o funcionamento do sistema.

A implementação no PostgreSQL, por meio do Supabase, demonstrou que o modelo atende às necessidades operacionais da biblioteca, garantindo controle rigoroso sobre usuários, funcionários, livros, autores e operações de empréstimo. Os testes realizados com operações CRUD e a elaboração de relatórios comprovaram a capacidade do banco de dados de manipular, consultar e proteger informações de forma eficiente.

Com isso, o projeto alcançou seu objetivo principal: oferecer uma solução confiável para o tratamento de dados, reduzindo inconsistências e melhorando a gestão das diversas unidades da Biblioteca Aurora. O banco desenvolvido constitui uma base estável para futuras integrações, expansões e implementação de novos módulos do sistema.