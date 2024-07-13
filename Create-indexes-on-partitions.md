# Articles

```sql
DO $$ 
DECLARE 
    partition_number INT;
BEGIN
    FOR partition_number IN 0..4 LOOP
        EXECUTE format('CREATE INDEX articles_light_index_%s ON articles_light_partition_%s
                        USING hnsw (embedding, vector_cosine_ops);', partition_number, partition_number);
    END LOOP;
END $$;

```

Inspired by https://supabase.com/blog/matryoshka-embeddings