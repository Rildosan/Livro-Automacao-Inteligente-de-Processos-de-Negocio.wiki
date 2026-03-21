<b>Parte 5 – Aspectos Avançados na Automação Inteligente de Processos de Negócio com IA e Agentes<br>
Capítulo 17 – RAG (Retrieval-Augmented Generation – Geração Aumentada por Recuperação) – Estudo de Caso</b><br>
<br>
<b>Resumo</b><br>
O capítulo 17 explica como o RAG pode ser usado na automação inteligente de processos de negócio para tornar as respostas da IA mais precisas, atualizadas e alinhadas aos documentos reais da empresa. A ideia central é que modelos de linguagem, sozinhos, têm conhecimento limitado e estático. Por isso, quando o processo depende de políticas, contratos, normas, procedimentos ou outros documentos internos e externos, é necessário complementar a IA com um mecanismo que recupere essas informações no momento da consulta. É exatamente esse o papel do RAG: buscar trechos relevantes em uma base documental e usá-los como contexto para gerar respostas mais confiáveis. 

O texto mostra que o funcionamento do RAG envolve duas grandes etapas. A primeira é a ingestão dos documentos, quando arquivos como PDFs são carregados, tratados, divididos em partes menores e transformados em embeddings, que são representações numéricas do significado do texto. Depois, esses dados são armazenados em um banco de dados vetorial, junto com metadados que ajudam na organização e rastreabilidade. A segunda etapa acontece quando o usuário faz uma pergunta. Essa pergunta também é transformada em embedding, comparada com os vetores armazenados e usada para recuperar os trechos mais parecidos em significado. Em seguida, esses trechos são enviados ao modelo de linguagem, que monta uma resposta com base nesse contexto recuperado. 

O capítulo também destaca que a qualidade dos dados é um ponto crítico para o sucesso do RAG. Se os documentos estiverem incompletos, incorretos, desatualizados, contraditórios ou contiverem dados sensíveis sem tratamento adequado, a resposta da IA também poderá ser ruim ou até perigosa. Por isso, o texto reforça a importância de trabalhar com dados confiáveis, atuais, consistentes e aderentes à LGPD. Além disso, mostra que o RAG é especialmente útil quando o processo exige conhecimento específico do negócio, atualização frequente, rastreabilidade, auditoria e redução do risco de respostas inventadas. 

Na parte prática, o capítulo apresenta um exemplo de implementação com Supabase, OpenAI e n8n. Primeiro, é criada no Supabase uma estrutura com tabela, índices e função de busca para armazenar os embeddings dos documentos. Depois, são construídos dois workflows no n8n: um para ingestão dos PDFs e outro para consulta, recuperação e resposta via chat. Nesse fluxo, o agente de IA atua como orquestrador, usando o banco vetorial como fonte de conhecimento e a LLM para redigir a resposta final ao usuário. Ao final, o capítulo conclui que o RAG amplia de forma concreta o valor da IA na automação de processos, pois permite incorporar documentos reais do negócio às respostas, reduz alucinações e melhora a qualidade, a segurança e a confiabilidade das decisões apoiadas por IA. 
<br>
<br>
Exemplo de Workflow com n8n, RAG, IA, Agentes e Supabase Vector Store  

Primeiro vamos apresentar os scripts em SQL (deverá ser utilizado no SQL Editor) no Supabase.<BR>
**- Requer conta gratuita ou paga válida no Supabase**<BR>

<B>1 - Script de criação da **tabela** para armazenar documentos (Exemplo: PDF)</B><BR>
<I>create extension vector;<BR>
-- Create a table to store your documents<BR>
create table documents (<BR>
  id bigserial primary key,<BR>
  content text, -- corresponds to Document.pageContent<BR>
  metadata jsonb, -- corresponds to Document.metadata<BR>
  embedding vector(1536) -- 1536 works for OpenAI embeddings, change if needed<BR>
);</I><BR>
<BR>
**Script para a criação dos índices**:<BR>
1. Criação do índice HNSW (Recomendado para melhor performance de busca)<BR>
O operador 'vector_cosine_ops' é usado para Similaridade de Cosseno, que é o padrão para embeddings da OpenAI.<BR>
<BR>
<I>CREATE INDEX ON documents USING hnsw (embedding vector_cosine_ops)<BR>
WITH (m = 16, ef_construction = 64);</I><BR>
<BR>
<B>2. (Opcional) Criação de um índice GIN para a coluna de metadados<BR></B>
Isso permite que você filtre por metadados (ex: buscar apenas documentos de um autor) de forma instantânea antes ou durante a busca vetorial.<BR>
<BR>
<I>CREATE INDEX ON documents USING gin (metadata);</I><BR>
<BR>
<B>3 - Script de criação da Função de consulta para a tabela que armazena documentos<BR></B>
<I>-- Create a function to search for documents<BR>
create function match_documents (<BR>
  query_embedding vector(1536),<BR>
  match_count int default null,<BR>
  filter jsonb DEFAULT '{}'<BR>
) returns table (<BR>
  id bigint,<BR>
  content text,<BR>
  metadata jsonb,<BR>
  similarity float<BR>
)<BR>
language plpgsql<BR>
as $$<BR>
#variable_conflict use_column<BR>
begin<BR>
  return query<BR>
  select<BR>
    id,<BR>
    content,<BR>
    metadata,<BR>
    1 - (documents.embedding <=> query_embedding) as similarity<BR>
  from documents<BR>
  where metadata @> filter<BR>
  order by documents.embedding <=> query_embedding<BR>
  limit match_count;<BR>
end;<BR>
$$;</I><BR>
<BR>

## **Workflow no n8n**
<img width="1129" height="538" alt="image" src="https://github.com/user-attachments/assets/8481040a-5452-4404-861a-bfe241c408b0" />


**Arquivo JSON contendo o código do Workflow Exemplo de RAG **
- [text]Download RAG (url) https://drive.google.com/file/d/1wzDn1MYMpscxVDJdRHdMjbVnRO05icvc/view?usp=drive_link




