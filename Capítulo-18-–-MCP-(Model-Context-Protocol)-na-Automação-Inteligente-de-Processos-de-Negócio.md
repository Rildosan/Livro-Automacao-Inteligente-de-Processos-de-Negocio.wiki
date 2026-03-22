<b>Parte 5 – Aspectos Avançados na Automação Inteligente de Processos de Negócio com IA e Agentes<br>
Capítulo 18 – MCP (Model Context Protocol) na Automação Inteligente de Processos de Negócio</b><br>
<br>
<b>Resumo</b><br>
O capítulo 18 apresenta o MCP (Model Context Protocol) como um recurso importante para tornar workflows de automação inteligente de processos de negócio mais organizados, modulares e fáceis de manter. A ideia central é que, em automações mais avançadas, os workflows precisam se conectar a vários serviços externos, como e-mail, calendário, banco de dados e outras ferramentas. Sem uma padronização, isso aumenta a complexidade do desenvolvimento. Nesse contexto, o MCP é mostrado como um protocolo padrão que funciona como um “adaptador” entre os modelos de IA e os serviços externos, facilitando essas integrações. 

O texto explica que o MCP usa uma arquitetura cliente-servidor. De um lado, existe o MCP Client, que faz a chamada; do outro, o MCP Server, que concentra e disponibiliza recursos, ferramentas e prompts para que a IA execute ações de forma padronizada. O capítulo destaca que isso ajuda a resolver o problema de criar integrações separadas para cada serviço, além de melhorar a manutenção, a visualização e o gerenciamento do workflow. Também reforça que o MCP é útil em cenários como automação corporativa, integração com sistemas e uso de IA conectada ao “mundo real”. 

Na parte prática, o estudo de caso trata de um problema comum em sistemas ERP: usuários fazem solicitações, mas nem sempre recebem resposta adequada, o que gera insatisfação. Para melhorar esse cenário, foi criada uma automação com canais de entrada por chat e e-mail. Um agente de IA classifica cada solicitação em categorias como bug, incidente, requisição de serviço ou sugestão de nova funcionalidade. Depois, com apoio do MCP, o workflow aciona os serviços corretos, como Jira, Notion, Gmail e Google Calendar. Primeiro, foi criada uma versão inicial com um canal; depois, o projeto evoluiu para uma versão mais completa com dois canais, seguindo uma abordagem iterativa e incremental. 

Por fim, o capítulo mostra que, além do MCP, outra forma de reduzir a complexidade é usar subworkflows com o node Call n8n Workflow Tool. Essa abordagem é útil quando uma tarefa exige etapas intermediárias de processamento antes da resposta final. A conclusão do texto é que o MCP e o reuso de subworkflows ajudam a construir automações mais modulares, simples e sustentáveis. Assim, reduzir a complexidade técnica não é apenas uma questão de arquitetura, mas também uma forma de gerar mais valor para as pessoas por meio de automações mais eficientes e fáceis de evoluir. 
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