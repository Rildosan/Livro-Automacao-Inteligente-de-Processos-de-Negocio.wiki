<b>Parte 5 – Aspectos Avançados na Automação Inteligente de Processos de Negócio com IA e Agentes<br>
Capítulo 18 – MCP (Model Context Protocol) na Automação Inteligente de Processos de Negócio</b><br>
<br>
<b>Resumo</b><br>
O capítulo 18 apresenta o MCP (Model Context Protocol) como um recurso importante para tornar workflows de automação inteligente de processos de negócio mais organizados, modulares e fáceis de manter. A ideia central é que, em automações mais avançadas, os workflows precisam se conectar a muitos serviços externos, como e-mail, calendário, bancos de dados, Jira, Notion e outros sistemas. Sem uma padronização, isso aumenta a complexidade do desenvolvimento e dificulta a visualização, a manutenção e a evolução da solução. Nesse contexto, o MCP é apresentado como um protocolo padrão que ajuda a simplificar essas integrações, funcionando como um adaptador entre os modelos de IA e os serviços externos. 

O texto explica que o MCP adota uma arquitetura cliente-servidor. De um lado, o MCP Client faz a chamada; do outro, o MCP Server concentra e disponibiliza os recursos, ferramentas e prompts necessários para que a IA execute ações de forma padronizada. O capítulo mostra que isso resolve o problema de criar integrações separadas para cada ferramenta, reduzindo o esforço de conexão entre modelos de IA e múltiplos serviços. Além disso, reforça que o MCP é útil para análise de dados, automação corporativa e assistentes inteligentes, pois amplia a capacidade das IAs de interagir com o “mundo real” de forma prática e segura. 

Na parte prática, o estudo de caso trata de um problema comum em sistemas ERP: usuários enviam solicitações, mas muitas vezes não recebem resposta adequada, gerando insatisfação com as áreas de tecnologia e produto. Para melhorar essa experiência, foi criada uma automação com dois canais de entrada, chat e e-mail, capazes de receber mensagens sobre bugs, incidentes, requisições de serviço e sugestões de novas funcionalidades. O agente de IA classifica cada solicitação e, conforme o tipo identificado, aciona os serviços corretos, como Jira, Notion, Gmail e Google Calendar. Em um primeiro momento, esses serviços estavam diretamente acoplados ao workflow principal. Depois, com o uso do MCP, eles passaram a ser encapsulados em um MCP Server, deixando o workflow cliente mais limpo, simples e fácil de gerenciar. 

O capítulo também mostra que, além do MCP, outra forma de reduzir a complexidade é usar subworkflows com o node Call n8n Workflow Tool. Essa abordagem é útil quando uma tarefa exige processamento adicional, transformação de dados ou execução de etapas intermediárias antes da resposta final. Ao final, a principal conclusão do texto é que o MCP e o reuso de subworkflows ajudam a construir automações mais modulares, organizadas e sustentáveis. Assim, o capítulo encerra destacando que reduzir a complexidade técnica não é apenas uma questão de arquitetura, mas uma forma de gerar mais valor para as pessoas por meio de automações mais eficientes, compreensíveis e fáceis de evoluir. <br>
<br>
<br>
<b>Primeira Etapa - Primeira Versão</b><br>
<br>
<b>Workflow Atendimento de Solicitações - AS-IS</b><br>
<img width="888" height="351" alt="image" src="https://github.com/user-attachments/assets/36da2994-b3bb-4604-9d8c-946dff96d271" /><br>
Faça download:
<a href="https://drive.google.com/file/d/12Hfcry_peK1gIV9b0F20hGHTyDqFxVpx/view?usp=drive_link">Arquivo JSON do Workflow Atendimento de Solicitações (MCP Exemplo - 1)</a><br>
<br>
<b>Workflow Atendimento de Solicitações - TO-BE</b><br>
<img width="888" height="341" alt="image" src="https://github.com/user-attachments/assets/a14ad638-2623-429f-a2a9-ab314f2ce143" />
Faça download:
<a href="https://drive.google.com/file/d/1KbLbl4Ab90JW0h_AlpwLIRGGuWob8_jc/view?usp=sharingk">Arquivo JSON do Workflow Atendimento de Solicitações - TO-BE (MCP Exemplo - 2)</a><br>
<br>
<b>Workflow MCP Server Exemplo 2 - TO-BE</b><br>
<img width="888" height="421" alt="image" src="https://github.com/user-attachments/assets/20887883-ddfd-4c97-87aa-217c3fbcf8e5" />
Faça download:
<a href="https://drive.google.com/file/d/1l7KqPmPUQGcVgPg7fA12h-tPz60Ci60M/view?usp=drive_link">Arquivo JSON do Workflow MCP Server - TO-BE (MCP Server Exemplo 2)</a><br>
<br>
<b>Segunda Etapa - Segunda Versão</b><br>
<br>
<b>Workflow Atendimento de Solicitações Versão 2</b><br>
<img width="888" height="279" alt="image" src="https://github.com/user-attachments/assets/0548d9c4-e1e4-4fed-9f3e-52e93f4eabd3" /><br>
Faça download:
<a href="https://drive.google.com/file/d/1Gy3yqhKynTUPRczttbuCTpMtYQd0l0k9/view?usp=sharing">Arquivo JSON do Workflow Atendimento de Solicitações - Versão 2</a><br>
<br>
<br>
<b>Exemplo de uso da tool Call n8n Workflow Tool</b><br>
<b>Workflow Cadastro de Clientes </b><br>
<img width="888" height="404" alt="image" src="https://github.com/user-attachments/assets/1dc91c81-4521-4c37-8a17-fd9a28980fe4" /><br>
Faça download:
<a href="https://drive.google.com/file/d/1DBxwnh8M7DjFFN6iHRfHOAn77Gee6ji1/view?usp=sharing">Arquivo JSON do Workflow Atendimento de Solicitações - Versão 2</a><br>
<br>