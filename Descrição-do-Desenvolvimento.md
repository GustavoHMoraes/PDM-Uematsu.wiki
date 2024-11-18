## Desenvolvimento

### link do vídeo
https://drive.google.com/file/d/1nhrudK6F0rINC_hVbi6VFizLtyA0OdyW/view?usp=sharing

https://youtu.be/bk5ZZxRniO8?si=lJ9vmP9DtEnOWUet

## Biografia/Home Page
<img src="https://github.com/GustavoHMoraes/PDM-Uematsu/blob/main/img/BioPage.png" width="250"> <br>
### Classes:

*CDesc1:* Define os atributos de uma descrição, como texto, fonte, tamanho, cor, título, subtítulo e posição. <br>
*CImg:* Define os atributos para uma imagem, incluindo a posição, o caminho da imagem (img) e a legenda.<br>

### Estrutura Principal:

*main:* Função principal que inicia o aplicativo chamando runApp.<br>
*MyApp:* Widget principal do aplicativo que define o tema e configurações globais.<br>
*MyHomePage:* Tela inicial (stateful widget) com a estrutura do conteúdo.<br>

### Widgets e Funções:
*Scaffold*: Proporciona a estrutura básica da tela, incluindo a barra superior e o corpo.<br>
*PreferredSize e AppBar:* Configuram a barra superior customizada com ícones e navegação.<br>
*ListView:* Permite a rolagem dos widgets organizados verticalmente.<br>
*Container:* Usado para estruturar e estilizar seções de conteúdo.<br>
*Row e Column:* Organizam widgets horizontal e verticalmente.<br>
*Text:* Exibe as descrições textuais com estilização personalizada.<br>
*Image.asset via DecorationImage:* Renderiza imagens a partir do diretório assets.<br>

### Código:

```

body: ListView(
  children: [
    Container(
      margin: const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: Color.fromARGB(255, 160, 212, 220),
        borderRadius: BorderRadius.circular(8),
      ),
      padding: const EdgeInsets.all(10),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Container(
                width: 175,
                height: 175,
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.circular(8),
                  image: DecorationImage(
                    image: AssetImage(img1.img),
                    fit: BoxFit.cover,
                  ),
                ),
              ),
              const SizedBox(width: 15),
              Expanded(
                child: Text(
                  desc1.texto,
                  textAlign: TextAlign.justify,
                  style: TextStyle(
                    fontFamily: desc1.fonte,
                    fontSize: desc1.tamanho.toDouble(),
                    color: Color(desc1.cor),
                  ),
                ),
              ),
            ],
          ),
          const SizedBox(height: 10),
          Text(
            desc2.texto,
            textAlign: TextAlign.justify,
            style: TextStyle(
              fontFamily: desc2.fonte,
              fontSize: desc2.tamanho.toDouble(),
              color: Color(desc2.cor),
            ),
          ),
          // Continuação com mais seções e imagens...
        ],
      ),
    ),
  ],
),

```


## Trabalhos
<img src="https://github.com/GustavoHMoraes/PDM-Uematsu/blob/main/img/TrabalhoPag.png" width="250"> <br>
### Classes:
*CJogo:* Representa um jogo e a participação de Uematsu nele.<br>
*CTrabalho:* Representa um período ou atividade específica na carreira de Uematsu.<br>

### Widgets e funções
*TrabalhosPag:* Um widget StatelessWidget que estrutura a página principal com um ListView contendo seções e listas dinâmicas.
Utiliza objetos das classes CJogo e CTrabalho para organizar as informações exibidas.<br>
*buildSection:* Método para criar uma seção que inclui uma imagem, texto opcional e um bloco com o nome da empresa e o resumo do trabalho.
Aplica estilização com BoxDecoration para bordas arredondadas e fundo colorido.<br>
*buildJogos:* Método que retorna uma lista de widgets Container representando os jogos e suas descrições.
Usa o método map para iterar sobre os objetos CJogo e criar a interface de forma dinâmica. <br>

### Códigos
O trecho abaixo é central para estruturar o conteúdo da tela e mostra o uso das funções de construção dinâmicas (buildSection e buildJogos):
```

@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: const Text("Trabalhos"),
      centerTitle: true,
      backgroundColor: Color.fromARGB(255, 183, 212, 220),
    ),
    backgroundColor: const Color.fromARGB(255, 241, 243, 242),
    body: ListView(
      padding: const EdgeInsets.all(16),
      children: [
        buildSection(imgT1, descT1.texto, t1),
        ...buildJogos([ff, ffvi, ffvii, ffviii, ffix, ffx]),
        buildSection(imgT2, descT2.texto, t2),
        ...buildJogos([bd, lo, tls]),
        buildSection(imgT3, null, t3),
        ...buildJogos([dw, tj, nw, bm]),
        buildSection(imgT4, null, t4),
      ],
    ),
  );

```

## Artista/Links
<img src="https://github.com/GustavoHMoraes/PDM-Uematsu/blob/main/img/ArtistaPag.png" width="250"> <br>
### Classes:
*CLink:* Representa um link, com um titulo.<br>

### Widgets e Funções:

Função *_abrirLink:* Utiliza a função canLaunchUrl para verificar se o URL pode ser aberto. Se possível, usa launchUrl para abrir o link no modo externo. Caso contrário, lança uma exceção.<br>
### Código
O código principal da tela é o mapeamento dinâmico da lista de links para criar os botões:
```
...links.map((link) {
  return Padding(
    padding: const EdgeInsets.symmetric(vertical: 10),
    child: ElevatedButton(
      style: ElevatedButton.styleFrom(
        backgroundColor: const Color.fromARGB(255, 160, 212, 220),
        padding: const EdgeInsets.symmetric(vertical: 20, horizontal: 25),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(15),
        ),
      ),
      onPressed: () => _abrirLink(link.url),
      child: Text(
        link.titulo,
        style: const TextStyle(fontSize: 18, color: Colors.black),
      ),
    ),
  );
}).toList(),

```
## Musicas
<img src="https://github.com/GustavoHMoraes/PDM-Uematsu/blob/main/img/MusicaPag.png" width="250"> <br>
### Classes:
*CMusica:* Representa as músicas exibidas na tela. <br>

### Widget e funções:

Função *_abrirMusica:* Abre o link da música no navegador ou em outro aplicativo.
Caso o URL seja inválido, uma exceção é lançada.<br>
```

void _abrirMusica(String url) async {
  final Uri uri = Uri.parse(url);
  if (await canLaunchUrl(uri)) {
    await launchUrl(uri, mode: LaunchMode.externalApplication);
  } else {
    throw "Não foi possível abrir o link: $url";
  }
}

```

### Código

```

Expanded(
  child: ListView.builder(
    itemCount: musicas.length,
    itemBuilder: (context, index) {
      final musica = musicas[index];
      return Padding(
        padding: const EdgeInsets.all(16.0),
        child: Row(
          children: [
            Container(
              width: 80,
              height: 80,
              decoration: BoxDecoration(
                image: DecorationImage(
                  image: AssetImage(musica.imagem),
                  fit: BoxFit.cover,
                ),
                borderRadius: BorderRadius.circular(8),
              ),
            ),
            const SizedBox(width: 16),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    musica.titulo,
                    style: const TextStyle(
                      fontSize: 18,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  const SizedBox(height: 10),
                  ElevatedButton(
                    onPressed: () => _abrirMusica(musica.musica),
                    style: ElevatedButton.styleFrom(
                      backgroundColor: const Color.fromARGB(255, 160, 212, 220),
                      padding: const EdgeInsets.symmetric(
                          vertical: 10, horizontal: 20),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(8),
                      ),
                    ),
                    child: const Text(
                      'Ouvir',
                      style: TextStyle(fontSize: 16, color: Colors.black),
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      );
    },
  ),
),

```