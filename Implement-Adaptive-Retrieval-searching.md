https://supabase.com/blog/matryoshka-embeddings

# Articles

1. Create indexes

```sql
DO $$ 
DECLARE 
    partition_number INT;
BEGIN
    FOR partition_number IN 0..4 LOOP
        EXECUTE format('CREATE INDEX articles_light_index_%s ON articles_light_partition_%s
                        USING hnsw ((sub_vector(embedding, 512)::vector(512)) vector_ip_ops)
                        WITH (m = 32, ef_construction = 400);', partition_number, partition_number);
    END LOOP;
END $$;
```

2. For each code, create an adaptive method:

```sql
create or replace function match_articles_code_penal_adaptive(
  query_embedding halfvec(3072),
  match_count int
)
returns setof articles_code_penal
language sql
as $$
with shortlist as (
  select *
  from articles_code_penal
  order by
    sub_vector(embedding, 512)::vector(512) <#> (
      select sub_vector(query_embedding, 512)::vector(512)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embedding <#> query_embedding asc
limit least(match_count, 200);
$$;
```

# Legal Decisions

1. Create Indexes

```sql
DO $$ 
DECLARE 
    partition_number INT;
BEGIN
    FOR partition_number IN 0..2 LOOP
        EXECUTE format('CREATE INDEX legal_decisions_index_%s ON legal_decisions_partition_%s
                        using hnsw ((sub_vector("embeddings_OpenAI", 512)::vector(512)) vector_ip_ops)
                        with (m = 32, ef_construction = 400);', partition_number, partition_number);
    END LOOP;
END $$;
```

2. Create functions

```sql
create or replace function match_decisions_part_0_adaptive(
  query_embedding halfvec(3072),
  match_count int
)
returns setof legal_decisions_partition_0
language sql
as $$
with shortlist as (
  select *
  from legal_decisions_partition_0
  order by
    sub_vector("embeddings_OpenAI", 512)::vector(512) <#> (
      select sub_vector(query_embedding, 512)::vector(512)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by "embeddings_OpenAI" <#> query_embedding asc
limit least(match_count, 200);
$$;

[.....]
```

# Doctrines

1. Create Indexes

```sql
DO $$ 
DECLARE 
    partition_number INT;
BEGIN
    FOR partition_number IN 0..2 LOOP
        EXECUTE format('CREATE INDEX legal_doctrine_index_%s ON legal_doctrine_partition_%s
                        using hnsw ((sub_vector("embeddings_OpenAI", 512)::vector(512)) vector_ip_ops)
                        with (m = 32, ef_construction = 400);', partition_number, partition_number);
    END LOOP;
END $$;
```

2. Create functions

```sql
create or replace function match_doctrines_part_0_adaptive(
  query_embedding halfvec(3072),
  match_count int
)
returns setof legal_doctrine_partition_0
language sql
as $$
with shortlist as (
  select *
  from legal_doctrine_partition_0
  order by
    sub_vector("embeddings_OpenAI", 512)::vector(512) <#> (
      select sub_vector(query_embedding, 512)::vector(512)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by "embeddings_OpenAI" <#> query_embedding asc
limit least(match_count, 200);
$$;

[....]
```