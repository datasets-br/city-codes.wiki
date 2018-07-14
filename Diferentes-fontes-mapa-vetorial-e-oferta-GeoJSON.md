Alguns exemplos para comparação:

* [TopoJSON](https://github.com/topojson/topojson): reduz o GeoJSON a ~20% do original, ver como rodar com simples make no [carolinabigonha/br-atlas](https://github.com/carolinabigonha/br-atlas).<br/> O TopoJSON também preserva a consistência topológica entre fronteiras comuns, tipicas das divisões administrativas (ver explicações [topojson/us-atlas](https://github.com/topojson/us-atlas)).

* Estado do Acre: [2Mb pelo OSM bruto (e desatualizado)](https://github.com/datasets-br/state-codes/blob/master/data/dump_osm/AC.geojson), [0,40Mb de municipal-brazilian-geodata](https://github.com/luizpedone/municipal-brazilian-geodata/blob/master/data/AC.json) e [0,30Mb idem-minified](https://github.com/luizpedone/municipal-brazilian-geodata/blob/master/minified/AC.min.json).

Quanto à redução obtida pelo JSON-minify, deve-se tomar o cuidado com o objetivo do projeto.

* https://github.com/getify/JSON.minify
* confira [package/jsonminify](https://www.npmjs.com/package/jsonminify) ([teste](https://www.browserling.com/tools/json-minify)).