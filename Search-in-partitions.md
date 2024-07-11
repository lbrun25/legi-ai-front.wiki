SQL requests to search in partitioned tables.

# Articles

```sql
CREATE OR REPLACE FUNCTION match_articles_light (
  query_embedding vector(1536),
  match_threshold float,
  match_count int,
  partition_index int
)
RETURNS TABLE (
  id bigint,
  content text,
  number text,
  similarity float
)
LANGUAGE plpgsql
STABLE
AS $$
BEGIN
  RETURN QUERY EXECUTE format(
    'SELECT 
       t.id,
       t."embeddedText",
       t.number,
       1 - (t.embedding <=> $1) as similarity
     FROM articles_light_partition_%s t
     WHERE t.embedding <=> $1 < 1 - $2
     ORDER BY t.embedding <=> $1
     LIMIT $3',
    partition_index
  ) USING query_embedding, match_threshold, match_count;
END;
$$;
```

# Decisions

```sql
CREATE OR REPLACE FUNCTION match_decisions (
  query_embedding vector(1536),
  match_threshold float,
  match_count int,
  partition_index int
)
RETURNS TABLE (
  id bigint,
  ficheArret text,
  number text,
  similarity float
)
LANGUAGE plpgsql
STABLE
AS $$
BEGIN
  RETURN QUERY EXECUTE format(
    'SELECT 
       t.id,
       t."ficheArret",
       t.number,
       1 - (t.embeddings <=> $1) as similarity
     FROM legaldecisions_part_%s t
     WHERE t.embeddings <=> $1 < 1 - $2
     ORDER BY t.embeddings <=> $1
     LIMIT $3',
    partition_index
  ) USING query_embedding, match_threshold, match_count;
END;
$$;
```

# Doctrines

```sql
CREATE OR REPLACE FUNCTION match_doctrines (
  query_embedding vector(1536),
  match_threshold float,
  match_count int,
  partition_index int
)
RETURNS TABLE (
  id bigint,
  paragrapheContent text,
  paragrapheNumber text,
  similarity float
)
LANGUAGE plpgsql
STABLE
AS $$
BEGIN
  RETURN QUERY EXECUTE format(
    'SELECT 
       t.id,
       t."paragrapheContent",
       t."paragrapheNumber",
       1 - (t.embeddings <=> $1) as similarity
     FROM legaldoctrine_part_%s t
     WHERE t.embeddings <=> $1 < 1 - $2
     ORDER BY t.embeddings <=> $1
     LIMIT $3',
    partition_index
  ) USING query_embedding, match_threshold, match_count;
END;
$$;
```
