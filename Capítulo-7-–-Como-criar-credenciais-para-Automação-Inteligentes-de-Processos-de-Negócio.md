<b>Capítulo 7 – Como criar credenciais para Automação Inteligentes de Processos de Negócio <br>
Parte 3 - Automação Inteligente de Processos de Negócio: n8n, IA e Agente</b>

<b>Resumo:</b>
O capítulo 7 explica a importância das credenciais na plataforma n8n para conectar workflows a serviços, aplicativos e sistemas externos de forma segura. O texto mostra que um workflow não funciona de maneira isolada: para automatizar processos de negócio, ele precisa se integrar com outras soluções por meio de APIs e credenciais, como chaves de API, OAuth2, usuário e senha. O capítulo também destaca que essas credenciais funcionam como pontes seguras, permitindo que a automação seja mais robusta, eficiente e alinhada às práticas de segurança e governança.  

Ao longo do capítulo, o leitor aprende como criar e gerenciar credenciais na n8n, entendendo suas principais funções, como autenticação, armazenamento criptografado, reutilização em vários workflows e proteção por chave de criptografia da instância. O texto apresenta exemplos práticos de criação de credenciais para diferentes serviços, como Groq, Google Gemini, OpenAI, Anthropic e Gmail, mostrando que cada provedor possui exigências próprias, mas que a lógica geral envolve gerar a credencial no serviço, cadastrar na n8n e validar a conexão. O capítulo também reforça que a documentação oficial e o uso de Assistentes de IA podem acelerar bastante esse processo.  

Na parte final, o capítulo chama atenção para cuidados importantes, como não compartilhar credenciais, armazená-las de forma segura e, quando necessário, usar HTTPS com proxy reverso para atender requisitos de segurança. A recomendação prática apresentada é usar um proxy reverso, como Caddy, principalmente em ambientes locais ou self-hosted. A conclusão reforça que dominar a criação e o gerenciamento de credenciais é essencial para viabilizar integrações seguras e ampliar o potencial da Automação Inteligente de Processos de Negócio com n8n.  

Exemplo de uso do conceito de credencial
