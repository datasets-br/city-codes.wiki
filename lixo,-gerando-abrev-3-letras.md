
```sql
CREATE SCHEMA IF NOT EXISTS abbrev;

CREATE FUNCTION abbrev.consoants(
	p_x text,  -- any input word
	p_preserveFirst boolean DEFAULT true  -- flag
) RETURNS text AS $f$
  SELECT string_agg(x,'') 
  FROM regexp_split_to_table($1,'') WITH ORDINALITY t (x,a) 
  WHERE (p_preserveFirst AND a=1) OR x not IN ('A','E','I','O','U') 
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION abbrev.3letter_by_rule_from_array(
	p_list text[] -- the name spplited into array
	p_rule text -- the rule to be used to obtain the 3-letter abbreviation 
) RETURNS text AS $f$
   SELECT CASE 
     WHEN $2='cut1' THEN substr($1[1],1,3)
     WHEN $2='cutcons1' THEN substr(abbrev.consoants($1[1],true),1,3)


$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION abbrev.apply_rules(
	p_x text  -- any city name. E.g. 'São José dos Campos' or 'Manaus'
) RETURNS jsonb AS $f$
  SELECT jsonb_build_object(
    'r1',abbrev.3letter_from_array(x,'cut1'),
    'r2',abbrev.3letter_from_array(abbrev.drop_prep_pt(x),'inits12_initlast'),
    'r3',abbrev.3letter_from_array(abbrev.drop_prep_pt(x),'init1_cut2'),
    'r4',abbrev.3letter_from_array(x,'init1_cutcons1'),
    'r5',abbrev.3letter_from_array(x,'cutcons1')
  ) FROM regexp_split_to_array( upper(unaccent(trim(p_x))) , '[\s\.,;\-]+') t(x)
$f$ LANGUAGE SQL IMMUTABLE;
```