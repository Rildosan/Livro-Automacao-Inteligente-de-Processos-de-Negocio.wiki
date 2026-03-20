<b>Parte 5 – Aspectos Avançados na Automação Inteligente de Processos de Negócio com n8n, IA e Agentes<br>
Capítulo 14 - Subprocesso e Reuso na Automação Inteligente de Processos de Negócio</b><br>
<br>
<b>Resumo</b><br>
O capítulo 14 mostra como o uso de subprocessos e reuso pode tornar a automação inteligente de processos mais simples, organizada e eficiente. A ideia central é que partes de um processo podem ser separadas em subworkflows, permitindo melhor visualização do fluxo e, principalmente, reaproveitamento de lógicas já construídas. O texto faz uma ligação entre a BPMN e a plataforma n8n, mostrando que o subprocesso embutido se aproxima do subworkflow interno, enquanto o subprocesso reutilizável se aproxima do subworkflow externo. Com isso, o capítulo destaca que o reuso gera ganhos de tempo, redução de custos, padronização, facilidade de manutenção, escalabilidade e maior qualidade nas automações. 

Para demonstrar isso na prática, o capítulo apresenta um estudo de caso sobre a consulta de score de crédito a partir do CPF do solicitante. O problema de negócio era reduzir a fricção no processo de solicitação de crédito, permitindo que a pessoa soubesse antes se atendia aos critérios mínimos. Para isso, foi planejada uma automação com definição dos dados necessários, regras de negócio, interface com o usuário e classificação do score de crédito. A solução utiliza uma interface em formato de chat, uma tabela de dados para armazenar CPF e score, um subworkflow externo para validar o CPF e um subworkflow interno para obter o score. Depois disso, um agente de IA analisa o risco de crédito e devolve ao usuário uma resposta curta, humanizada e orientativa, de acordo com as regras definidas. 

O capítulo também mostra que a automação foi construída seguindo o ciclo PDCA: primeiro houve o planejamento, depois a implementação, os testes e, por fim, os ajustes necessários antes da homologação da versão final. Os testes consideraram cenários como CPF válido com score, CPF válido sem score e CPF inválido. Ao final, o texto conclui que o uso de subworkflows facilita a construção de automações mais alinhadas à visão de processos, melhora a experiência do usuário e reforça a importância do reuso como prática essencial para criar soluções mais sustentáveis, consistentes e preparadas para evolução contínua. 
<br>
<br>
<b>Processo de Negócio: Score de Crédito</b><br>
<img width="880" height="306" alt="image" src="https://github.com/user-attachments/assets/f9ad2e82-a037-4d8e-a10a-bb1faff688b7" /><br>
Faça download:
<a href="https://drive.google.com/file/d/1MjnUbS7tkMs1H5qHic7LDjtyaWok8_mr/view?usp=sharing"> Diagrama de Processos de Negócio </a><br>
<br>
<b>Workflow: Score de Crédito</b><br>
<img width="858" height="336" alt="image" src="https://github.com/user-attachments/assets/d3227947-1b0a-46a0-b5b2-0efdddb5c9ec" /><br>
Faça download:
<a href="https://drive.google.com/file/d/1cesaLZ7X6Ma5Ou-4bs2ZYkDTcEHUxAJi/view?usp=sharing"> Arquivo JSON do Workflow Score de Crédito </a><br>
<br>
<b>Subworkflow: Validar CPF</b><br>
<img width="543" height="197" alt="image" src="https://github.com/user-attachments/assets/247997a1-786c-4b5e-a0ab-f34c2da5fef3" /><br>

Faça download:
<a href="https://drive.google.com/file/d/1QDaiHWU1U20mGasTJZGOR4OUr6Q6nsfN/view?usp=sharing"> Arquivo JSON do Subworkflow: Validar CPF </a><br>
<br>
