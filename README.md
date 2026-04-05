# Dindin - Plataforma de Educação e Gestão Financeira

O projeto é uma atividade da disciplina de Desenvolvimento Web, desenvolvida para aplicar os conceitos ministrados em aula até o momento: HTML, CSS e Bootstrap. A partir desse contexto, o Dindin consiste em um protótipo para gestão de finanças pessoais, focado em usabilidade, design responsivo e educação financeira. O objetivo principal é auxiliar o usuário na organização de suas finanças, bem como instruí-lo sobre investimentos e doações.

## Sobre o Projeto

O Dindin propõe uma interface de controle financeiro intuitiva e educativa. Como uma alternativa a planilhas complexas e de difícil compreensão, este projeto buscou prototipar uma experiência de usuário (UX) em que o controle de gastos, a criação de metas e o acompanhamento de investimentos ocorram em um ambiente visualmente agradável e simplificado.

Atualmente, o projeto funciona como um protótipo de interface (Front-end), demonstrando a arquitetura da informação, o fluxo de navegação e a responsividade em diferentes dispositivos.

## Tecnologias Utilizadas

A stack tecnológica foi selecionada visando leveza, compatibilidade e agilidade na estilização:

**HTML5:** Estruturação semântica de todas as páginas.

**CSS3:** Estilização customizada (utilizando variáveis de cor, efeitos de transição, hover e layout).

**Bootstrap 5.3:** Framework CSS principal, aplicado para a construção do sistema de grids responsivos, tipografia e componentes base (como cards, botões e barras de navegação).

 **Bootstrap Icons:** Biblioteca de ícones vetorizados, plicando os conceitos de vetorização discutidos em sala de aula, para enriquecer a interface visual.

## Principais Funcionalidades (Telas)

A navegação do sistema foi dividida em módulos que buscam atender às necessidades do usuário de forma intuitiva, permitindo a realização de atividades essenciais com poucos cliques.

1. **Dashboard (index.html):** Atua como a tela inicial, oferecendo uma visão geral que inclui Salário, Gastos e Saldo, além de um gráfico simplificado da evolução do orçamento. A tela é totalmente integrada: ao clicar em "adicionar uma nova transação" ou "ver histórico", o usuário é imediatamente redirecionado para as respectivas áreas, centralizando as ações principais. Dessa forma, com poucos cliques o usuário consegue fazer as principais tarefas do sistema já na tela principal.
2. **Adicionar (form.html):** Formulário para inserção de receitas e despesas com categorização. Essa divisão facilita a identificação dos centros de custo, permitindo um controle financeiro mais rigoroso.
3. **Histórico (historico.html):** Tabela de transações com filtros dinâmicos de ano e mês, acompanhada de uma barra de pesquisa para facilitar a localização de registros passados.
4. **Investimentos (investir.html):** Painel avançado que exibe o patrimônio total e lucros. Destaca-se por apresentar um gráfico de barras construído puramente com CSS. Conta também com uma seção de educação financeira integrada para orientar o usuário sobre como e onde investir, além de mostrar os rendimentos caso o usuário já tenha investido.
5. **Metas e Caridade (metas.html / caridade.html):** Interfaces dedicadas ao planejamento futuro e ao impacto social. A aba de metas permite o estabelecimento de objetivos claros para o dinheiro economizado, para que assim o usuário tenha um objetivo em mente para economizar. Já a aba de caridade foi pensada para conectar o usuário a ONGs, igrejas e ações voluntárias, incentivando o apoio a pessoas em situação de vulnerabilidade.
6. **Perfil (perfil.html):** Área destinada ao gerenciamento da conta, configurações de segurança e preferências de notificação. Inclui a funcionalidade de "Sair", que redireciona o usuário simulando o retorno à tela de **Login**.

## Destaques Técnicos e Arquitetura

Como o escopo do projeto foi focado inteiramente no Front-end, sem a utilização de bibliotecas JavaScript complexas (como Chart.js ou React), foi necessário adotar soluções criativas fundamentadas apenas em marcação e estilo:

* **Gráficos Nativos em CSS:** O gráfico de "Evolução do Patrimônio" (na tela de investimentos) foi construído integralmente com HTML e Flexbox. A partir da criação de containers (.bar-wrapper), as alturas (height: %) foram manipuladas de forma nativa. Isso assegura o carregamento instantâneo do gráfico, sem dependência de scripts externos.
* **Design System Consistente:** Foram aplicadas variáveis no CSS (:root) para padronizar a paleta de cores (baseada em tons de verde e menta). Isso garantiu consistência visual (UI) em todo o sistema, facilitando a manutenção futura ou a eventual implementação de um "Dark Mode".
* **Responsividade:** Utilização extensiva das classes de Grid do Bootstrap (como col-md-4, flex-lg-row) para assegurar que tabelas, gráficos e painéis se adaptem de maneira fluida a telas de smartphones, tablets e desktops.

## Como Executar o Projeto

Tratando-se de um projeto estático (HTML e CSS), a execução é direta, não exigindo a instalação de dependências ou a configuração de servidores locais.

Uma alternativa para rodar esse projeto:

1. Faça o clone deste repositório:
   ```bash
   ``bash
   git clone [https://github.com/Annanicacio/Sistema-de-Gest-o-Financeira---Dindin.git](https://github.com/Annanicacio/Sistema-de-Gest-o-Financeira---Dindin.git)
2. Navegue até a pasta do projeto em sua máquina.

3. Dê um duplo clique no arquivo login.html (ou index.html) para abri-lo em seu navegador de preferência.

4. Navegue pelos menus para testar as transições e a responsividade da interface.
