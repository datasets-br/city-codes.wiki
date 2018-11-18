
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

CREATE FUNCTION abbrev.drop_prep_pt(
	p_words text[]  -- any input word
	-- ,p_lang text DEFAULT 'pt'  -- flag
) RETURNS text[] AS $f$
  SELECT array_agg(x) 
  FROM unnest($1) WITH ORDINALITY t(x,a)
  WHERE a=1 OR x not IN ('e', 'da', 'de', 'do', 'das', 'dos')
$f$ LANGUAGE SQL IMMUTABLE;


CREATE FUNCTION abbrev.letters3_by_rule_from_array(
	p_list text[], -- the name spplited into array
	p_rule text -- the rule to be used to obtain the 3-letter abbreviation 
) RETURNS text AS $f$
   SELECT substr(x,1,3)
   FROM ( SELECT CASE 
     WHEN $2='cut1' THEN  array_to_string($1,'')
     WHEN $2='init1_cutcons1' THEN  abbrev.consoants( array_to_string($1,''), true )
     WHEN $2='init1_cut2' and array_length($1,1)>1 
          THEN substr($1[1],1,1) || array_to_string($1[2:],'')
     WHEN $2='inits12_initlast'  and array_length($1,1)>2  
          THEN substr($1[1],1,1) || substr($1[2],1,1)|  |xxxxxxxx
     ELSE NULL
     END
   ) t(x)
   WHERE length(x)>2
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION abbrev.apply_rules(
	p_x text  -- any city name. E.g. 'São José dos Campos' or 'Manaus'
) RETURNS jsonb AS $f$
  SELECT jsonb_build_object(
    'r1',abbrev.letters3_by_rule_from_array(x,'cut1'),
    'r2',abbrev.letters3_by_rule_from_array(abbrev.drop_prep_pt(x),'inits12_initlast'),
    'r3',abbrev.letters3_by_rule_from_array(abbrev.drop_prep_pt(x),'init1_cut2'),
    'r4',abbrev.letters3_by_rule_from_array(x,'init1_cutcons1'),
    -- r4='r5',abbrev.letters3_by_rule_from_array(x,'cutcons1')
  ) FROM regexp_split_to_array( upper(unaccent(trim(p_x))) , '[\s\.,;\-]+') t(x)
$f$ LANGUAGE SQL IMMUTABLE;
```