<b>Parte 4 – Praticando a Automação Inteligente de Processos de Negócio com n8n, IA e Agentes<br>
Capítulo 13 – Estudo de Caso: A Interação Humana na Automação Inteligente de Processos de Negócio.</b><br>
<br>
<b>Resumo</b><br>
O capítulo 13 mostra como incluir a interação humana na automação inteligente de processos de negócio, usando o conceito de Human-In-The-Loop (HITL). A ideia central é que nem todo processo deve ser totalmente automatizado. Em algumas situações, a participação humana continua sendo necessária para aprovar, autorizar, revisar ou assumir responsabilidade por decisões importantes. O estudo de caso apresentado aplica esse conceito à Gestão da Informação Documentada da ISO 9001:2015, mostrando que é possível usar IA e agentes para automatizar várias etapas do processo, desde que exista controle, rastreabilidade, governança e definição clara de responsabilidades. 

O texto também discute uma questão importante: se o uso de IA em processos da ISO 9001 é aderente à norma. A conclusão é que sim, desde que a organização mantenha regras bem definidas, trilha de auditoria, controle de versões, critérios de revisão e um responsável formal pelo processo. A partir dessa análise, o capítulo define uma decisão de governança: os agentes de IA podem elaborar, revisar, publicar e atualizar documentos, mas a aprovação final deve ser feita por um humano designado. Essa escolha fortalece a conformidade com a norma e reduz riscos de não conformidade em auditorias. 

Na parte prática, o capítulo apresenta o projeto de automação do processo de criação de documentos, como POP e IT, na plataforma n8n. O trabalho começa com o planejamento, definição de dados, tipos de documentos, papéis e responsabilidades, além da criação de tabelas para registrar aprovadores, documentos e mudanças de status. Também é criada uma interface de usuário para solicitar novos documentos, enviando as informações ao workflow. Depois, o projeto avança para a execução do fluxo em quatro fases: elaboração, revisão, aprovação e publicação. Nessa estrutura, atuam múltiplos agentes de IA com funções diferentes, como elaborar o documento, revisar sua qualidade, corrigir problemas quando necessário e preparar o conteúdo para publicação. A interação humana aparece na etapa de aprovação, quando o fluxo aguarda a decisão do aprovador antes de continuar.  

Por fim, o capítulo mostra que a automação precisa ser testada e validada em diferentes cenários, incluindo fluxo normal, retrabalho automático quando a revisão não atinge a qualidade esperada, ausência de aprovador e rejeição do documento. As lições aprendidas reforçam que os resultados dependem do modelo de IA utilizado, da qualidade dos prompts e da prática contínua de experimentar, medir e ajustar. A conclusão do estudo é que a automação inteligente com interação humana pode trazer ganhos reais de tempo, esforço e custo, ao mesmo tempo em que mantém conformidade com a ISO 9001:2015 e preserva a responsabilidade humana onde ela é indispensável. 

<b>Processo de Negócio - Diagrama</b>
Processo: Gestão de Informação Documentada (ISO 9001:2015)
<img width="886" height="543" alt="image" src="https://github.com/user-attachments/assets/713afd5d-c1af-4b7c-b3a0-3d33b3e65003" /><br>
Faça download:
<a href="https://drive.google.com/file/d/1_B1IMeBPAiaUg9ffSLRZ2GpSi6qdfOCY/view?usp=sharing"> Diagrama de Processos de Negócio </a>
<br>
<br>
<b>Exemplo de Prompt para criação da Interface do Usuário</b>
<img width="886" height="763" alt="image" src="https://github.com/user-attachments/assets/3d468249-7ce3-414d-b367-4b9c7982ae0e" /> <br>
Faça download:
<a href="https://drive.google.com/file/d/1v1GeY-BX3imuZcLkkZkDowCDh9t5oflW/view?usp=sharingg"> Prompt para criação da Interface do Usuário </a>
<br>
<br>
<b>Workflow Gestão de Informação Documentada (ISO 9001:2015)</b><br>
<img width="942" height="170" alt="image" src="https://github.com/user-attachments/assets/ba63561a-5f54-4e37-adce-1ae6ebc5c326" /> <br>
Faça download:
<a href="https://drive.google.com/file/d/1P9kZbyT1X-lEtKsqbqOxAv1qNe4eVda1/view"> Arquivo JSON do Workflow Gestão de Informação Documentada  </a>
<br>

