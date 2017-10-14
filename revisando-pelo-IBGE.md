```sql
CREATE FOREIGN TABLE tmpcsv_city_codes (
	-- cd /tmp; git clone https://github.com/datasets-br/city-codes.git
	name text,
	state text,
	wdId text,
	idIBGE int,
	lexLabel text,
	creation int,
	extinction int,
	postalCode_ranges text,
	notes text
) SERVER csv_files OPTIONS ( 
     filename '/tmp/city-codes/data/br-city-codes.csv', --change
     format 'csv', 
     header 'true'
);

-- obtido em https://github.com/chandez/Estados-Cidades-IBGE ou outro
-- \d municipio     Table "public.municipio"  tem id, codigo, uf, nome.

create view vw_municipio AS select oficial.name2lex(nome) as lexlabel, nome, uf, codigo from municipio;

select t.*, c.codigo
from vw_municipio c inner join tmpcsv_city_codes t ON t.lexlabel=c.lexlabel AND t.state=c.uf;



---

SELECT cep.metahash1, cep.cidade, c2.name, c2.state, c2.wdid, c2.idibge, cep.cep
FROM tmpcsv_city_codes c2 INNER JOIN vw_cep cep ON cep.metahash1 = c2.state||metaphone(c2.name,4)
WHERE (lower(c2.state) ||';'|| c2.lexlabel) NOT IN (
  select distinct v.lexlabel 
  FROM vw_cep v INNER JOIN tmpcsv_city_codes c 
       ON lower(c.state)||';'||c.lexLabel = v.lexlabel
) 
ORDER BY 1
```
