
Exemplos:
```sql
-- lista arquivos JSON das cidades do Estado de São Paulo:
select pg_ls_dir('/opt/gits/city-codes-BR/data/dump_wikidata/SP'); 
 -- recupera uma claim específica:
SELECT (x->'claims'->'P402'->0->>'value')::bigint AS osm_id
FROM (
  select  pg_read_file('/opt/gits/city-codes-BR/data/dump_wikidata/SP/Itabera.json',true)::jsonb
) t(x);
```

## Função de varredura 

```sql
CREATE or replace FUNCTION ingest.cityfolder_input_files(
  p_fpath text DEFAULT '/opt/gits/city-codes-BR/data/dump_wikidata'
) RETURNS TABLE (
  fid int, cityname text, fname text, ctype text, is_valid boolean, fmeta jsonb
) AS $f$

  WITH t0 AS ( SELECT rtrim(p_fpath,'/') AS fpath )
  , t1 AS (
    SELECT f as cityname,
           t0.fpath ||'/'|| f as f
    FROM pg_ls_dir((SELECT fpath FROM t0)) t(f), t0
    WHERE    f ~ '^[A-Z]{2,2}\-[A-Za-z]+$'
  ), tres AS (
    SELECT cityname, fname, 'std' AS ctype,
         to_jsonb( pg_stat_file(fpath||'/'||fname) ) || jsonb_build_object('fpath',fpath) fmeta
    FROM (  -- t2:
      SELECT cityname,
             f||'/'||'input' as fpath,
             pg_ls_dir(f||'/'||'input') as fname
      FROM t1
      ORDER BY 1,3
    ) t2
  ) SELECT * from t2

$f$ language SQL immutable;

```
