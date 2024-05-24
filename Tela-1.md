Essa pagina ira mostrar a localização das praias no mapa, para ela utilizaremos AppBar: Para criar uma barra de opções que vai conter três widgets iconbutton dentro. ficando fixa na parte inferior da tela seus parametro são:
* title: Widget;
* actions: List<Widget>
* backgroundColor: Color
* elevation: double
* leading: Widget
* bottom: PreferredSizeWidget

já os parametros do iconbutton: 

* Icon(Icons.home).
* onPressed: () { print("Botão pressionado!"); }.
* iconSize: 30.0.
* color: Colors.blue.
* tooltip: "Botão de Casa".
* alignment: Alignment.center.

Já na parte de cima utilizaremos TextField para criar uma barra de pesquisa. Seus parametros são:

* decoration: InputDecoration(value)
* keyboardType: TextInputType.text
* textInputAction: TextInputAction.done
* style: TextStyle(color: Colors.blue)
* onChanged: (value) 
* onSubmitted: (value)
* maxLength: 30

E para o mapa, utilizaremos uma biblioteca google_maps_flutter para integrar o google maps com o app. Seus parametros são:

* initialCameraPosition: CameraPosition
* onMapCreated: (GoogleMapController controller)
* markers: {Marker()}
* polylines: {Polyline()}
* circles: {Circle()}
* mapType: MapType.normal

![imagem_2024-05-23_231035536](https://github.com/kakacodee/PAM---Sampraia/assets/149586377/df8497b5-92e5-4bd9-83d9-edf9e58cdf50)