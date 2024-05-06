# Quando tiver interesse em subir dados
Olá, `fulano`. Tudo bem?

Ficamos muito felizes em saber do seu interesse em subir dados no nosso data lake

Caso você queira participar da nossa reunião diária e entender melhor como subir os dados, ela ocorre de segunda a sexta, às 12h, na sala-dados-1 do nosso canal do Discord: [link discord](https://discord.gg/yW7UGe7jhh)

Caso você já tenha os dados tratados e prontos para serem disponibilizados, você pode marcar uma reunião com a gerente de dados (Laura Amaral) e alinhar a melhor maneira de subirmos os dados. [link do Calendly](https://calendly.com/laura-amaral/30min)

Agradecemos imensamente a mensagem desde já. Aguardamos seu contato.
Abraços


***

# Quando não conseguir acessar dados que são muito pesados
Olá, `fulano`! Tudo bem?

Esses dados que você tem interesse são muito grandes e por isso para acessá-los sugerimos reduzir o tamanho da consulta que você está executando. O processo é simples basta seguir  estas etapas:

Utilize a cláusula WHERE para restringir os dados ao recorte desejado. Limite a consulta a um período específico, região ou outro critério relevante para sua análise. Consulte quais as partições desse conjunto para otimizar ainda mais a sua consulta

Evite carregar colunas irrelevantes para o seu trabalho. Após a  cláusula SELECT especifique apenas as colunas que você realmente precisa. O BigQuery armazena os dados de maneira colunar, o que significa que a cada coluna que você não inclui na sua consulta o processamento reduz proporcionalmente.   

Caso deseje levar esses dados para o Python/R/Stata, recomendamos usar a função read_sql do nosso pacote e aplicar as dicas acima. Assim, você pode levar apenas o recorte desejado que você fez através da consulta.

Segue o link do nosso tutorial de sql, poderá ajuda-lo em sua consulta: https://www.youtube.com/watch?v=fMo54j1GL6U&t=2s

Caso ainda tenha dúvidas não hesite em nos chamar 

Abraços,


***

# Quando pedirem informações sobre dados que não estão no nosso datalake

Olá, `fulano`! Tudo bem?

Agradecemos o seu contato.

Os dados que você procura estão apenas mapeados como uma fonte externa e não estão presentes em nosso serviço de data lake. Isso significa que não temos informações sobre ele, para além do que já está no nosso site. Para ter acesso às informações que você precisa, recomendamos entrar em contato diretamente com o órgão responsável pela disponibilização desses dados.

Atenciosamente,

***

# Quando pedirem para mudar informações cadastrais pessoais

Olá, `fulano`! Tudo bem?

Agradecemos o seu contato!

É importante esclarecer que não somos os responsáveis pela produção dos dados em nossa plataforma, apenas disponibilizamos dados que já são públicos .
Para conseguir o que deseja, recomendamos que você entre em contato diretamente com o órgão responsável pela produção e divulgação dos dados.

Atenciosamente,

***

# Quando questionarem nossos dados

Olá, `fulano`! Tudo bem?

Obrigado por nos procurar e nos informar sobre o problema com os dados.

Para entendermos melhor a situação e te ajudar precisamos que você nos envie a consulta SQL ou código que você está utilizando para consultar os dados. Assim, nossa equipe poderá analisar o problema e identificar a possível causa da inconsistência.

Assim que tivermos uma solução, entraremos em contato para te informar sobre o andamento da investigação e te apresentar os resultados.

Enquanto isso, caso tenha alguma dúvida ou precise de mais informações, não hesite em nos contatar pelos nossos canais de comunicação < link do discord>.

Agradecemos a sua compreensão e colaboração.

Atenciosamente,

