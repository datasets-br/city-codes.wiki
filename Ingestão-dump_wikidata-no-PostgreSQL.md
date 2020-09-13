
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
CREATE or replace FUNCTION ingest.wikidatafolder_input_files(
  p_fpath text DEFAULT '/opt/gits/city-codes-BR/data/dump_wikidata'
) RETURNS TABLE (
  cityname text, fname text, fmeta jsonb, jcontent jsonb
) AS $f$
  WITH t0 AS ( SELECT rtrim(p_fpath,'/') AS fpath )
  , t1 AS (
    SELECT f as statename,
           t0.fpath ||'/'|| f as f
    FROM pg_ls_dir((SELECT fpath FROM t0)) t(f), t0
  ), t3 AS ( 
    SELECT t1.statename, t1.f as fpath, t2.f2 as fname
    FROM t1, LATERAL pg_ls_dir(t1.f) t2(f2)
    -- WHERE f2 is json
) 
  SELECT statename, fname,
         to_jsonb( pg_stat_file(f) ) || jsonb_build_object('fpath',fpath) fmeta,
         pg_read_file(f,true)::jsonb as jcontent
  FROM  ( SELECT *, fpath ||'/'|| fname as f FROM t3 ) t4
$f$ language SQL immutable;
```
