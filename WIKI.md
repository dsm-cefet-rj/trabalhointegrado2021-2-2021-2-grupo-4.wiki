## SGHC – Sistema de Gerenciamento de Horas Complementares

### **Propósito:**
Auxiliar no gerenciamento das horas complementares de alunos de graduação de forma intuitiva e funcional.

### **Business Case:** 
Muitos alunos têm dificuldades para calcular suas horas de atividades complementares, como por exemplo: Informações salvas e espalhadas em lugares diferentes, que aumentam a chance do aluno perder esses registros; desconhecimento das regras relacionadas às atividades e aos diferentes cursos de graduação; gasto excessivo de tempo para organizar os documentos necessários para comprovar as horas e etc. Nosso sistema tem como objetivo agilizar a
 organização dos alunos de forma simples, onde o valor é o menor gasto de tempo e o registro das informações necessárias.

### **Processo de Negócio Principal:** 
Primeiro, o aluno entra no aplicativo e visualiza a tela principal (painel de resumo), que estará vazia pois ele não tem registros. Caso o mesmo não tenha login, será obrigado a se cadastrar para poder iniciar a utilização do sistema. O aplicativo apresenta as opções: 
* Visualização das “regras” de horas de acordo com o seu curso cadastrado no seu perfil.
* Cadastrar uma atividade informando o seu tipo (tipos de atividade disponibilizados pelo CEFET).
* Editar uma atividade já cadastrada, onde o sistema realiza o cálculo das horas já feitas e das horas faltantes a cada edição. As informações apresentadas no painel são as últimas informações editadas.
* Gerar relatório com os dados cadastrados e exportar.


### **Entidades:**
Atividade, TipoAtividade (Pesquisa, Extensão, Ensino e Conscientização HistóricoCultural ou Ambiental), Curso, Relatório.

### **Casos de uso:**
Manutenção das Atividades (4 casos de uso - CRUD - Create, Read, Delete e Update), Manutenção dos Cursos (4 casos de uso CRUD), Manutenção dos Tipos de atividade (4 casos de uso CRUD), Realizar cálculo das horas (1 caso de uso), Gerar Excel (1 caso de uso).
Total: 14 casos de uso. 

### **Telas a projetar em HTML:**
Painel com resumo das horas, Tela de cadastro das entidades, Tela de edição das atividades / cálculo de horas, Tela de exportação de excel.




*Alunos: Balthazar, Jorge Gabriel, Julia e Luiz Felipi.*