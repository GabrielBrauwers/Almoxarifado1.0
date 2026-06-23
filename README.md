# Almoxarifado 1.0

Sistema desktop de controle de almoxarifado escolar desenvolvido em Java com interface gráfica Swing, integração com banco de dados MySQL e autenticação via LDAP/Active Directory.


# Funcionalidades


Controle de estoque — cadastro, listagem, adição e alteração de itens com controle de quantidade disponível, emprestada, indisponível e inativa
Empréstimos — registro de retirada e devolução de itens por alunos e professores, com data/hora automática
Gerenciamento de usuários — cadastro, alteração, ativação/inativação e troca de senha, com suporte a perfil administrador
Auditoria — rastreamento de ações realizadas no sistema
Autenticação LDAP — integração com Active Directory para importação de listas de alunos e professores por OU (Organizational Unit)
Configurações — conexão com banco de dados e servidor LDAP configuráveis via interface gráfica, com persistência em arquivo .cfg
Visão geral — tela resumida do estado atual do estoque



# Tecnologias

CamadaTecnologiaLinguagemJava SEInterface gráficaSwing (NetBeans GUI Builder)Banco de dadosMySQL / MariaDBDriver JDBCMariaDB Java Client 2.7.2AutenticaçãoLDAP (javax.naming)IDEApache NetBeansBuildApache Ant


#Estrutura do projeto

Almoxarifado1.0/
├── src/
│   ├── Classes/       # Modelos de domínio (Estoque, Emprestimo, Item, Usuario...)
│   ├── DAO/           # Acesso a dados (EstoqueDAO, EmprestimoDAO, UsuarioDAO...)
│   ├── GUI/           # Telas da aplicação (Login, Principal, ListarEstoque...)
│   └── Util/          # Utilitários (Conexao, Ldap, acessoArquivo, TesteSenha)
├── lib/
│   ├── almox.cfg      # Arquivo de configuração (banco e LDAP)
│   └── MySQL/         # Driver JDBC MariaDB
└── build.xml          # Build Ant (NetBeans)


# Pré-requisitos


Java JDK 8 ou superior
MySQL ou MariaDB em execução (local ou rede)
Apache NetBeans (para abrir e compilar o projeto)
Servidor LDAP/Active Directory (opcional — necessário apenas para importar alunos/professores)



# Como executar


Clone o repositório:


bash   git clone https://github.com/seu-usuario/almoxarifado.git


Abra o projeto no NetBeans: File > Open Project e selecione a pasta Almoxarifado1.0
Configure o banco de dados MySQL e execute o script de criação das tabelas (se disponível)
Ao iniciar o sistema pela primeira vez, acesse Configurações para definir os dados de conexão com o banco
Execute o projeto com F6 ou pelo menu Run > Run Project



# Configuração do banco de dados

As configurações de conexão (servidor, porta, banco, usuário e senha) são salvas no arquivo lib/almox.cfg e podem ser alteradas diretamente pela tela de Configurações da aplicação.


# Observações


O sistema foi desenvolvido como projeto acadêmico para o curso de Bacharelado em Computação
A autenticação LDAP é voltada para ambientes escolares com Active Directory
O arquivo almox.cfg contém credenciais em texto — não deve ser versionado em repositórios públicos (adicione ao .gitignore)



#Licença

Projeto acadêmico — uso livre para fins educacionais.
