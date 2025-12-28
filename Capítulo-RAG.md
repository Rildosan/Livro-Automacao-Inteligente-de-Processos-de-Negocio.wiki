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



