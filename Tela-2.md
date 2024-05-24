A tela 2 mostrara todas as praia de São Paulo em uma lista, podendo classifica-las positivamente e negativamente. Nesta pagina continuaremos usando os widgets de textfield, iconbutton e appbar. Porém agora usaremos o icon button também para os símbolos de avaliação, também usaremos um widget text para os textos. Seus principais parâmetros são: 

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

![image](https://github.com/kakacodee/PAM---Sampraia/assets/131719356/ddda7156-db9b-4f9c-bdea-416584ec56e8)

