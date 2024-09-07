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
                        USING hnsw ((sub_vector(embedding, 256)::vector(256)) vector_ip_ops)
                        WITH (m = 32, ef_construction = 400);', partition_number, partition_number);
    END LOOP;
END $$;
```

2. Create methods

Ideally, it should be a single function that takes the partition index as a parameter.

```sql
create or replace function match_articles_light_part_0_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof articles_light_partition_0
language sql
as $$
with shortlist as (
  select *
  from articles_light_partition_0
  order by
    sub_vector(embedding, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embedding <#> query_embedding asc
limit least(match_count, 200);
$$;

create or replace function match_articles_light_part_1_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof articles_light_partition_1
language sql
as $$
with shortlist as (
  select *
  from articles_light_partition_1
  order by
    sub_vector(embedding, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embedding <#> query_embedding asc
limit least(match_count, 200);
$$;

create or replace function match_articles_light_part_2_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof articles_light_partition_2
language sql
as $$
with shortlist as (
  select *
  from articles_light_partition_2
  order by
    sub_vector(embedding, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embedding <#> query_embedding asc
limit least(match_count, 200);
$$;


create or replace function match_articles_light_part_3_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof articles_light_partition_3
language sql
as $$
with shortlist as (
  select *
  from articles_light_partition_3
  order by
    sub_vector(embedding, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embedding <#> query_embedding asc
limit least(match_count, 200);
$$;


create or replace function match_articles_light_part_4_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof articles_light_partition_4
language sql
as $$
with shortlist as (
  select *
  from articles_light_partition_4
  order by
    sub_vector(embedding, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embedding <#> query_embedding asc
limit least(match_count, 200);
$$;
```

## Articles large

For each code, create an adaptive method:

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
                        using hnsw ((sub_vector(embeddings, 256)::vector(256)) vector_ip_ops)
                        with (m = 32, ef_construction = 400);', partition_number, partition_number);
    END LOOP;
END $$;
```

2. Create functions

```sql
create or replace function match_decisions_part_0_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof legal_decisions_partition_0
language sql
as $$
with shortlist as (
  select *
  from legal_decisions_partition_0
  order by
    sub_vector(embeddings, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embeddings <#> query_embedding asc
limit least(match_count, 200);
$$;

create or replace function match_decisions_part_1_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof legal_decisions_partition_1
language sql
as $$
with shortlist as (
  select *
  from legal_decisions_partition_1
  order by
    sub_vector(embeddings, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embeddings <#> query_embedding asc
limit least(match_count, 200);
$$;

create or replace function match_decisions_part_2_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof legaldecisions_part_2
language sql
as $$
with shortlist as (
  select *
  from legaldecisions_part_2
  order by
    sub_vector(embeddings, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embeddings <#> query_embedding asc
limit least(match_count, 200);
$$;
```

# Doctrines

1. Create Indexes

```sql
DO $$ 
DECLARE 
    partition_number INT;
BEGIN
    FOR partition_number IN 0..2 LOOP
        EXECUTE format('CREATE INDEX legal_doctrine_index_%s ON legaldoctrine_part_%s
                        using hnsw ((sub_vector(embeddings, 256)::vector(256)) vector_ip_ops)
                        with (m = 32, ef_construction = 400);', partition_number, partition_number);
    END LOOP;
END $$;
```

2. Create functions

```sql
create or replace function match_doctrines_part_0_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof legaldoctrine_part_0
language sql
as $$
with shortlist as (
  select *
  from legaldoctrine_part_0
  order by
    sub_vector(embeddings, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embeddings <#> query_embedding asc
limit least(match_count, 200);
$$;

create or replace function match_doctrines_part_1_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof legaldoctrine_part_1
language sql
as $$
with shortlist as (
  select *
  from legaldoctrine_part_1
  order by
    sub_vector(embeddings, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embeddings <#> query_embedding asc
limit least(match_count, 200);
$$;

create or replace function match_doctrines_part_2_adaptive(
  query_embedding vector(1536),
  match_count int
)
returns setof legaldoctrine_part_2
language sql
as $$
with shortlist as (
  select *
  from legaldoctrine_part_2
  order by
    sub_vector(embeddings, 256)::vector(256) <#> (
      select sub_vector(query_embedding, 256)::vector(256)
    ) asc
  limit match_count * 8
)
select *
from shortlist
order by embeddings <#> query_embedding asc
limit least(match_count, 200);
$$;
```