A tela 2 mostrara todas as praia de São Paulo em uma lista, sendo classificadas positivamente e negativamente. Nesta pagina usaremos os widgets de TextFormField, ListTile, Text, icon, appbar, bottomBar e AssetImage. Porém agora usaremos o icon button também para os símbolos de avaliação, também usaremos um widget text para os textos. Seus principais parâmetros são: 

* Text('Olá, mundo!').
* Text('Texto Estilizado', style: TextStyle(color: Colors.blue, fontSize: 18)).
* Text('Texto Centralizado', textAlign: TextAlign.center).
* Text('نص عربي', textDirection: TextDirection.rtl).
* Text('Texto Longo', overflow: TextOverflow.ellipsis).
* Text('Texto Muito Longo', maxLines: 2).
* Text('Texto Longo', softWrap: true).
* Text('Texto', textScaleFactor: 1.5).

E para as imagens utilizaremos o widget image. Seus principais parâmetros são:

* Image(image: AssetImage('assets/imagem.png'))
* Image(image: AssetImage('assets/imagem.png'), width: 100, height: 100)
* Image(image: AssetImage('assets/imagem.png'), fit: BoxFit.cover)
* Image(image: AssetImage('assets/imagem.png'), alignment: Alignment.center)
* Image(image: AssetImage('assets/imagem.png'), repeat: ImageRepeat.repeat)
* Image(image: AssetImage('assets/imagem.png'), color: Colors.blue, colorBlendMode: BlendMode.darken)

* Contamos também com o ListTile(para criar a lista de resultados), onde estavam contidos as imagens das praias, icones e o nome delas (AssetImage, icon e Text, respectivamente).

* Na Appbar criamos o TextFormField com seu icone (para criar a barra de pesquisa)

* Na BottomAppBar adicionamos 3 icones: Whatsapp, mapas e mais informações (que levará para o nosso site).


![8d4d8e1b-727b-4ee4-8c8f-baaf35f1a423](https://github.com/kakacodee/PAM---Sampraia/assets/131719356/519c20ac-c6ea-4c5b-a611-0a5879a494c0)
