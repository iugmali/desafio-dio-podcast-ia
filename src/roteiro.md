Fala, pessoal! Seja muito bem-vindo ao Async/Await Café, o podcast onde a gente espera o café ficar pronto e aproveita para falar de JavaScript.
Eu sou o Guilherme Almeida, engenheiro de software, e hoje o assunto é um trio que quase todo dev usa sem nem perceber: split, join e replace. Pega a sua xícara, que a gente começa já.
Pensa comigo: quase tudo que chega no seu código vem como texto. O nome que a pessoa digitou no formulário, a URL da página, o CSV que o financeiro mandou, a resposta de uma API, a linha de um arquivo de log.
Antes de virar número, data ou objeto, tudo isso é string. E é aí que entram os três métodos de hoje. Eles resolvem uns noventa por cento dos problemas com texto, e o resto geralmente é uma combinação deles.
Um aviso importante: strings em JavaScript são imutáveis. Nenhum desses métodos altera o texto original, todos devolvem um valor novo. Guarda isso, porque a gente volta nesse ponto mais adiante.
Vamos começar pelo split. Ele pega uma string e quebra em pedaços a partir de um separador, devolvendo um array. É o método de quem precisa tirar informação de dentro de um texto. Por exemplo: se você tem o nome completo Maria Clara Souza e quebra pelo espaço, recebe três pedaços: Maria, Clara e Souza.
Caso de uso número um: ler CSV. Uma linha com nome, idade e cidade separados por vírgula vira um array quando você usa o split com a vírgula, e aí você acessa cada campo pelo índice. Não substitui uma biblioteca de CSV para casos complicados, mas para arquivos simples resolve rapidinho.
Caso dois: ler a URL. Quer saber os segmentos do caminho? É só quebrar pela barra, e os pedaços aparecem. Caso três: contar as palavras de um texto, quebrando pelos espaços e olhando o tamanho do array.
E tem um truque que eu adoro: usar o split com uma string vazia, que quebra o texto em caracteres. Foi assim que muita gente aprendeu a inverter uma palavra: quebra em caracteres, inverte o array e junta de volta. Já dá o gancho para o nosso próximo método.
Se o split quebra, o join cola. Ele pega um array e junta todos os elementos em uma única string, usando o separador que você escolher. Se você tem as palavras async, await e café, e junta com espaço, recebe a frase async await café.
O caso de uso clássico é montar slug de URL. Você pega o título de um post, coloca tudo em minúsculo, quebra em palavras e junta com hífen.
Outro caso comum: exibir uma lista para a pessoa usuária. Um array de tags vira javascript, node, react quando você junta com vírgula e espaço. E para montar uma query string, você junta os pares com o e comercial.
Um detalhe que pega muita gente: se você não passar nada, o join usa a vírgula como separador padrão. Então, quando aparecer vírgula sobrando na tela, olha se não esqueceu o argumento.
Agora o replace. Ele troca um trecho do texto por outro. Recebe o que procurar e o que colocar no lugar. Imagine uma mensagem de boas-vindas com um marcador no lugar do nome. Você troca o marcador por Ana, e a mensagem sai personalizada.
Caso de uso um: templates simples, como esse. Caso dois: limpar dados. CPF com pontos e traço? Com uma expressão regular que troca tudo que não é dígito por nada, você deixa só os números.
Caso três: padronizar texto. Tirar espaços duplos, trocar quebras de linha por espaço, remover caracteres que atrapalham uma busca. É o tipo de coisa que aparece em todo sistema que recebe dado digitado por gente.
Agora, a pegadinha mais famosa. Com uma string como primeiro argumento, o replace troca só a primeira ocorrência. Para trocar todas, você tem duas saídas: uma expressão regular com a flag g, ou o replaceAll, que chegou justamente para facilitar a vida.
E lembra da imutabilidade? É aqui que ela morde. Se você pedir para trocar a letra a pela letra b e não guardar o resultado em lugar nenhum, o texto original continua igualzinho. Sempre atribua o retorno a uma variável.
O poder aparece quando você encadeia os métodos. Vou te dar dois exemplos do dia a dia.
Primeiro: gerar um slug. O título é Manipulação de Strings em JS. A gente passa para minúsculas, quebra pelos espaços, junta com hífen e, no fim, usa o replace para remover tudo que não for letra, número ou hífen.
Uma observação: acentos como o do ç e do ã também caem nessa limpeza. Para um slug de verdade, vale normalizar o texto antes. Fica de lição de casa e de assunto para um próximo episódio.
Segundo exemplo: formatar um nome. Chega joão da silva, com espaço sobrando no começo, no fim e no meio. Você tira os espaços das pontas, quebra por espaços, coloca a primeira letra de cada palavra em maiúscula e junta de volta. O resultado é João Da Silva.
Repara no padrão: quebrar com split, transformar cada pedaço, colar com join. Esse esquema resolve uma quantidade absurda de problemas, e o replace entra como faxina antes ou depois.
Antes de fechar, três cuidados rápidos, daqueles que eu já aprendi errando.
Primeiro: esquecer que strings são imutáveis. Nenhum dos três altera a variável original, então guarde o retorno.
Segundo: usar o replace esperando trocar tudo. Com texto simples, só a primeira ocorrência muda. Use o replaceAll ou uma expressão regular com a flag g.
Terceiro: separador que não existe. Se o split não encontra o separador, você recebe um array com o texto inteiro dentro. Vale conferir o formato do dado antes de confiar nele.
E um bônus: com emoji e caracteres especiais, o split com string vazia pode quebrar um símbolo no meio. Para texto com emoji, prefira o Array.from. Esse também é um bom tema para outro episódio.
Então, para recapitular: o split quebra o texto em pedaços, o join cola os pedaços de volta, e o replace troca o que precisar ser trocado. Juntos, eles dão conta de formatar nomes, limpar CPFs, gerar slugs, ler arquivos simples e muito mais.
Se você quer praticar, a missão da semana é pegar um texto bagunçado do seu projeto, desses com espaço sobrando ou separador esquisito, e arrumar usando só esses três métodos. Depois me conta como foi.
Se o episódio ajudou, compartilha com aquele colega que ainda concatena string na mão, e deixa o seu comentário com sugestões para os próximos temas.
Eu sou o Guilherme Almeida e esse foi o Async/Await Café de hoje.