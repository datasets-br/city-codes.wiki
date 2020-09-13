
Exemplos:
```sql
select pg_ls_dir('/opt/gits/city-codes-BR/data/dump_wikidata/SP'); -- lista cidades de são paulo (json's)

select  (pg_read_file('/opt/gits/city-codes-BR/data/dump_wikidata/SP/Itabera.json',true)::jsonb)->'claims'->'P402'->0->'value'; -- recupera uma claim
```



