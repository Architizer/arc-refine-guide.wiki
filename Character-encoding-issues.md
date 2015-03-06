#### Overview

When creating a new project, make sure the proper encoding is set. 
* Data we work with typically uses UTF-8 encoding
* However, the Awards website uses ISO-8859-1
* Design tools & creative suites might use UTF-17 & BOM
* Sometimes corruptions in data cannot be recovered, in which case you can try the following recipes

1) Find abnormal characters: Facet > Customized Facet > Unicode char-code <br>
2) Highlight towards the graph's end <br>
3) Click Edit Cells > Transform and paste in a recipe <br>



###### General Recipe

value.replace(' ¿', '¿') .replace('Ã„', 'Ä').replace('Ã…', 'Å').replace('Ã¤', 'ä').replace(' ª', 'ª').replace('Ã€', 'À').replace('Ã', 'Á').replace('Ãƒ', 'Ã').replace('Ã', 'à').replace('Ã¡', 'á').replace('Ã£', 'ã').replace('Ã¥', 'å').replace('Ã†', 'Æ').replace('Ã¦', 'æ').replace('Ã‡', 'Ç').replace('Ã§', 'ç').replace('Ãˆ', 'È').replace('Ã‰', 'É').replace('Ã‹', 'Ë').replace('Ã¨', 'è').replace('Ã©', 'é').replace('Ãª', 'ê').replace('Ã«', 'ë').replace('ÃŒ', 'Ì').replace('Ã', 'Í').replace('ÃŽ', 'Î').replace('Ã', 'Ï').replace('Ã¬', 'ì').replace('Ã­', 'í').replace('Ã¯', 'ï').replace('Ã®', 'î').replace('Ã‘', 'Ñ').replace('Ã±', 'ñ').replace('Ã´', 'ô').replace(' º', 'º').replace('Ã’', 'Ò').replace('Ã“', 'Ó').replace('Ã”', 'Ô').replace('Ã•', 'Õ').replace('Ã˜', 'Ø').replace('Ã–', 'Ö').replace('Ã²', 'ò').replace('Ã³', 'ó').replace('Ãµ', 'õ').replace('Ã¶', 'ö').replace('Ã¸', 'ø').replace('ÃŸ', 'ß').replace('Ã›', 'Û').replace('Ã™', 'Ù').replace('Ãš', 'Ú').replace('Ãœ', 'Ü').replace('Ã¹', 'ù').replace('Ãº', 'ú').replace('Ã»', 'û').replace('Ã¼', 'ü').replace('Ã¿', 'ÿ').replace('à‡', 'ç').replace('à˜', 'ø').replace('Å¢', 'Ţ').replace('Åž', 'Ş').replace('à“', 'ó').replace('à“', 'ó' ).replace('Ä˜', 'ę').replace('àŸ', 'ß').replace('à•', 'õ').replace('‚Äô','’')

value.replace('√É∆í√Ç¬∂','ö').replace('√É∆í√Ç¬©','é').replace('√É∆í√Ç‚Äì','Ö').replace('√É∆í√Ç¬°', 'á').replace('√É∆í√Ç¬≠','í').replace('√É∆í√Ç¬£','ã').replace('√É∆í√Ç¬Å','Á').replace('l√É∆í√Ç¬≤','ò').replace('√É∆í√Ç¬ß','ç').replace('√É∆í√Ç≈∏','ß').replace('√É∆í√Ç‚Ä¶','Å').replace('√É∆í√Ç¬§','ä').replace('√É∆í√Ç¬∏','ø').replace('√É∆í√Ç¬•','å').replace('√É∆í√Ç¬≥','ó').replace('√É∆í√Ç¬®','è').replace('√É‚Äö√Ç¬Æ','®').replace('√É‚Ä¶√Ç¬°a','š').replace('√É∆í√Ç¬©','é').replace('√É∆í√Ç¬±','ñ').replace('√É∆í√Ç¬¥','ô').replace('√É‚Äö√Ç¬¥','').replace('√É∆í√Ç','à').replace('à≈°','Ú').replace('à¬º','ü').replace('ƒü','ğ').replace('√á','Ç').replace('√É‚Äö√Ç¬™','ª').replace('√∂','ö').replace('√º','ü').replace('√±','ñ').replace('√©','é').replace('√£','ã').replace('√°','á').replace('‚Ä¶','…').replace('‚Äì','–').replace('√≠','í').replace('≈°','š').replace('√®','è').replace('√∫','ú')

###### Accents to non-accents
```
value.replace('á', 'a').replace('Á', 'A').replace('À', 'A').replace('â', 'a').replace(' ', 'A').replace('å', 'a').replace('Å', 'A').replace('ä', 'a').replace('Ä', 'A').replace('ã', 'a').replace('Ã', 'A').replace('æ', 'ae').replace('Æ', 'AE').replace('ç', 'c').replace('Ç', 'C').replace('ð', 'o').replace('Ð', 'D').replace('é', 'e').replace('É', 'E').replace('è', 'e').replace('È', 'E').replace('ê', 'e').replace('Ê', 'E').replace('ë', 'e').replace('Ë', 'E').replace('í', 'i').replace('Í', 'I').replace('ì', 'i').replace('Ì', 'I').replace('î', 'i').replace('Î', 'I').replace('ï', 'i').replace('Ï', 'I').replace('ñ', 'n').replace('Ñ', 'N').replace('ó', 'o').replace('Ó', 'O').replace('ò', 'o').replace('Ò', 'O').replace('ô', 'o').replace('Ô', 'O').replace('ö', 'o').replace('Ö', 'O').replace('õ', 'o').replace('Õ', 'O').replace('ø', 'o').replace('Ø', 'O').replace('œ', 'oe').replace('Œ', 'OE').replace('ú', 'u').replace('Ú', 'U').replace('ù', 'u').replace('Ù', 'U').replace('û', 'U').replace('Û', 'U').replace('ü', 'u').replace('Ü', 'U').replace('ý', 'y').replace('Ý', 'Y').replace('ÿ', 'y').replace('Ÿ', 'Y').replace('à', 'a').replace('ß', 's')
```