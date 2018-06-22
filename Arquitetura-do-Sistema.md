# Arquitetura do Sistema

## Biblioteca utilizada. 

A biblioteca utilizada no desenvolvimento do FindClass é a Mosby, ela tem como objetivo ajudar os desenvolvedores a construir aplicativos Android modernos com uma arquitetura limpa Model-View-Presenter (MVP). À primeira vista, Mosby se parece muito com uma Framework mas ela é uma pequena biblioteca baseada em delegação. Você pode usar delegação e composição para integrar o Mosby em sua própria pilha de desenvolvimento. Portanto, você não está preso a limites de Frameworks.



## Model-View-Presenter (MVP).

O Model View Presenter (MVP) é uma variação do padrão de software MVC que também é usado para construção, principalmente, de interfaces gráficas. Assim como o MVC, o MVP auxilia o desenvolvedor em separar o código em camadas para que o código seja melhor estruturado. Ele é composto por três camadas: Model, View e Presenter.<br>
![MVP](https://i.imgur.com/ILNFmdQ.png)


**Model:** É responsável pelos dados que serão exibidos na interface do usuário. Poderíamos considerar como modelo, além dos dados, qualquer lógica de manipulação e acesso destes dados. <br><br>
**View:** Normalmente é implementado por uma Activity (também pode ser um Fragmento ou qualquer elemento UI, dependendo da estrutura do aplicativo), vai conter uma referência para o presenter.  <br><br>
**Presenter:** Pode ser criado pela Activity ou fornecido via injeção de dependência. A única responsabilidade da View é chamar métodos no Presenter toda vez que o usuário interage com ela. A interface Presenter age como intermediário entre a view e o model. Ele retira os dados do modelo e retorna para a view. Mas, diferente de típicos MVC, ele também decide o que acontece quando usuário interage com a view. <br><br>
## MVP no Android.
Quando falamos em desenvolvimento android acontece que a separação de conceitos não é bem definida e isso acaba gerando alguns problemas, já que para uma aplicação crescer, expandir e testar é necessário que essa separação seja bem clara. Ai que entra a principal vantagem do MVP já que ele ajuda bastante na separação desses conceitos.