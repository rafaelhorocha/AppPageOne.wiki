### Visão geral da aplicação

![image](https://github.com/user-attachments/assets/34719113-1506-475f-ad5d-9e246290fce1)

Acima, temos uma visão geral das telas do aplicativo, com a tela inicial da logo, a tela principal com os livros em destaque, a tela de descrição do livro escolhido, contendo sua sinopse e ficha técnica,  a tela de categorias com os principais gêneros literários, as telas dos gêneros em si (contendo os principais livros do gênero escolhido), a tela dos autores (contendo os principais escritores Best-sellers da história) e a tela de descrição do escritor, que contém sua Biografia e os livros escritos por ele.

### Tela de abertura

![image](https://github.com/user-attachments/assets/abccf756-64ff-4b18-9a36-a9678d8a1a4a)

Nessa tela, temos como finalidade uma breve aparição da logo, onde ocorrerá uma transição para a tela principal.

Widgets Utilizados:

- Image: Para representar a logo no centro da tela (Obs: a logo e o nome do aplicativo são imagens)

Nessa Tela, será utilizado apenas um widget principal.

Por ser apenas uma tela de abertura da logo, não será utilizada classes em seu elemento visual.

### Tela principal

![Captura de tela 2024-10-30 205843](https://github.com/user-attachments/assets/41afb246-1cec-4ba2-b574-efd6346e825b)

Essa tela tem como finalidade ser a principal tela do aplicativo, onde serão expostos os principais livros em destaque, e um carrossel inicial no topo com os livros mais famosos.

Widgets utilizados: 

- CarouselSlider: utilizado no carrossel de imagens no inicio da pagina.
- Row: Para alinhar os livros horizontalmente em fileiras.
- listView: permite que a fileira seja mais longa, permitindo a rolagem da fileira de livros.
- Column: para alinhar as fileiras de livro uma em cima da outra, de maneira vertical.
- gridView: para organizar os livros em formato de grade, comum em aplicativos e streamings.
- Image: utilizada para definir a imagem que será utilizada no carrossel e na capa dos livros em destaque.
- Text: Utilizada em elementos como o nome das fileiras.
- TextButton: utilizado nos botões em formato de texto presentes na barra de navegação superior.
- AppBar: Utilizada para a barra de navegação superior, com o nome do aplicativo, barra de pesquisa e botões para a navegação de tela.
- ElevatedButton: utilizado em botões com sombras, e será usado em elementos visuais como as capas de livros, que serão botões, e ao serem clicadas, redirecionarão para a tela de descrição dos livros.
- SingleChildScrollView: Utilizada para permitir que a tela seja rolável e haja mais fileiras de livros verticalmente.
- TextField: Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa.
- Icon: Utilizados em icones como a lupa da barra de pesquisa, setas usadas e outros elementos visuais da página.
- SmoothPageIndicator: Widget que fornece as bolinhas preenchidas no carrossel, indicando a posição atual.
- PageView: Utilizado para deslizar entre as imagens do carrossel.
- Container: Para agrupar elementos visuais, como os livros e outros elementos.

Esses serão os widgets utilizados para permitir que os elementos visuais da tela sejam feitos de acordo com o protótipo.

Classes/Atributos/Métodos utilizados na tela: 
  
Classe: 
- Livro

Atributos:
- CapaLivro, utilizado nas imagens dos botões e da capa dos livros em destaque, nas fleiras da tela.
- ImagemDesc, utilizada nas imagens do carrossel.

Métodos: 
- ClicarLivro(), método utilizado para clicar ao livro e abrir a tela de descrição.
- AtualizarCapaLivro(), pra atualizar a capa do livro.

Esses serão as classes, atributos e métodos utilizados nessa tela.

### Tela de Descrição dos livros

![image](https://github.com/user-attachments/assets/d01f6e5c-169d-4a40-9746-8a33bedab1aa)

Essa Tela tem como finalidade, mostrar a descrição detalhada de cada livro ao ser clicado, contendo sinopse, autor, classificação e gênero de cada livro, além de uma imagem representativa e a avaliação do livro em estrelas.

Widgets utilizados: 

- Column: para alinhar a sinopse e a ficha técnica, junto com a imagem, de maneira vertical.
- Image: utilizada para definir a imagem que será utilizada na descrição do livro escolhido.
- Text: Utilizada em elementos como o titulo, a sinopse e a ficha técnica.
- TextButton: utilizado nos botões em formato de texto presentes na barra de navegação superior.
- AppBar: Utilizada para a barra de navegação superior, com a logo do aplicativo, barra de pesquisa e botões para a navegação de tela.
- SingleChildScrollView: Utilizada para permitir que a tela seja rolável e haja mais texto verticalmente.
- TextField: Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa.
- Icon: Utilizados em icones como as estrelas selecionadas e outros elementos visuais da página.
- Row: para alinhar as estrelas horizontalmente.
- Container: Para agrupar elementos visuais, como os  textos e outros elementos.

Esses são os widgets utilizados para permitir que os elementos visuais da tela sejam feitos de acordo com o protótipo.

Classes/Atributos/Métodos utilizados na tela: 
  
Classes: 
- Livro (para os elementos de descrição)
- Avaliacao (para avaliar o livro);

Atributos:
- ImagemDesc, da classe Livro, utilizada na imagem representativa do livro.
- Sinopse, da classe Livro, utilizada no texto da sinopse descritiva do livro.
- Autor, da classe Livro, utilizada para compôr a ficha técnica do livro.
- Classificacao, da classe Livro, utilizada para compôr a ficha técnica do livro.
- Genero, da classe Livro, utilizada para compôr a ficha técnica do livro.
- Estrelas, da classe Avaliacao, utilizada para compor a parte de estrelas da avaliação do livro.

Métodos da Classe Livro: 
- ClicarLivro(), método utilizado para clicar ao livro e abrir a tela de descrição.
- AtualizarImagemDesc(), pra atualizar a imagem do livro.
- AtualizarSinopse(), pra atualizar a sinopse do livro.
- Atualizarclassificacao (), pra atualizar a classificação do livro.
- AtualizarAutor(), pra atualizar o Autor do livro.
- AtualizarGenero(), pra atualizar o Genero do livro.

Métodos da Classe Avaliacao: 
- AtualizarEstrelas(), pra atualizar as estrelas da avaliação do livro.
- selecionarEstrelas(), pra selecionar as estrelas da avaliação do livro.

acima estão as classes, atributos e métodos utilizados nessa tela.

### Tela das Categorias

![image](https://github.com/user-attachments/assets/fea18b59-7d8e-426e-850a-c9f248a7ceaa)

Essa tela tem como finalidade apresentar os principais gêneros literários, e ao clicar em um dos gêneros, será redirecionado para a tela com todos os livros desse Gênero.

Widgets utilizados: 

- Column: para alinhar os gêneros um em cima do outro.
- Image: utilizada para definir a imagem dos gêneros em destaque.
- Text: Utilizada nos nomes dos gêneros literários.
- TextButton: utilizado nos botões em formato de texto presentes na barra de navegação superior.
- AppBar: Utilizada para a barra de navegação superior, com o nome do aplicativo, barra de pesquisa e botões para a navegação de tela.
- ElevatedButton: utilizado em botões, e será usado em elementos visuais como as capas dos gêneros, que serão botões, e ao serem clicadas, redirecionarão para a tela dos livros de cada gênero.
- SingleChildScrollView: Utilizada para permitir que a tela seja rolável e haja mais botões de categorias verticalmente.
- TextField: Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa.
- Icon: Utilizados em icones como a lupa da barra de pesquisa, setas usadas e outros elementos visuais da página.
- Container: Para agrupar elementos visuais, como os gêneros e outros elementos.

Esses são os widgets utilizados para permitir que os elementos visuais da tela sejam feitos de acordo com o protótipo.

Classes/Atributos/Métodos utilizados na tela: 
  
Classes: 
- Genero (utilizando nome e imagem para compor os botões);

Atributos:
- Imagem, para compor a imagem de fundo do botão do Gênero lierário.
- Nome, para representar o nome do Gênero lierário.


Métodos: 
- AtualizarImagem(), pra atualizar a imagem do Gênero.
- AtualizarNome(), pra atualizar o nome do Gênero.

acima estão as classes, atributos e métodos utilizados nessa tela.

### Tela dos Livros de cada Gênero

![image](https://github.com/user-attachments/assets/eb772195-5a41-4f99-96ac-b868790de4be)

Essa tela tem como finalidade, apresentar todos os livros pretencentes ao gênero específico escolhido na página anterior.

Widgets utilizados: 

- Row: Para alinhar os livros horizontalmente em fileiras.
- Column: para alinhar as fileiras de livro uma em cima da outra, de maneira vertical.
- gridView: para organizar os livros em formato de grade, comum em aplicativos e streamings.
- Image: utilizada para definir a imagem que será utilizada na capa dos livros em destaque.
- Text: Utilizada em elementos como o nome do gênero.
- TextButton: utilizado nos botões em formato de texto presentes na barra de navegação superior.
- AppBar: Utilizada para a barra de navegação superior, com o nome do aplicativo, barra de pesquisa e botões para a navegação de tela.
- ElevatedButton: utilizado em botões com sombras, e será usado em elementos visuais como as capas de livros, que serão botões, e ao serem clicadas, redirecionarão para a tela de descrição dos livros.
- SingleChildScrollView: Utilizada para permitir que a tela seja rolável e haja mais fileiras de livros verticalmente.
- TextField: Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa.
- Icon: Utilizados em icones como a lupa da barra de pesquisa, setas usadas e outros elementos visuais da página.
- Container: Para agrupar elementos visuais, como os livros e outros elementos.

Esses são os widgets utilizados para permitir que os elementos visuais da tela sejam feitos de acordo com o protótipo.

Classes/Atributos/Métodos utilizados na tela: 
  
Classes: 
- Genero (utilizando o titulo da página);
- Livro (utilizando as capas dos livros em destaque);

Atributos:
- CapaLivro, da classe Livro, para representar a capa do livro em destaque na tela.
- Nome, da classe Genero, para representar o nome do Gênero lierário.

Métodos: 
- AtualizarNome(), da classe Genero, pra atualizar o nome do Gênero.
- ClicarLivro(), método utilizado para clicar ao livro e abrir a tela de descrição.
- AtualizarCapaLivro(), pra atualizar a capa do livro.

acima estão as classes, atributos e métodos utilizados nessa tela.

### Tela dos escritores Best-Sellers

![image](https://github.com/user-attachments/assets/0df19b06-43a2-4d9e-a0d4-347cf78c2242)

Essa Tela tem como finalidade, apresentar os principais escritores Best-sellers da história, e redirecionar para a tela da biografia do escritor escolhido, ao clicar em algum dos escritores expostos.

Widgets utilizados: 

- Row: Para alinhar os escritores horizontalmente em fileiras.
- Column: para alinhar as fileiras dos escritores uma em cima da outra, de maneira vertical.
- gridView: para organizar os escritores em formato de grade.
- Image: utilizada para definir a imagem que será utilizada para representar o escritor.
- Text: Utilizada em elementos como o nome do autor.
- TextButton: utilizado nos botões em formato de texto presentes na barra de navegação superior.
- AppBar: Utilizada para a barra de navegação superior, com o nome do aplicativo, barra de pesquisa e botões para a navegação de tela.
- ElevatedButton: utilizado em botões com sombras, e será usado em elementos visuais como os escritores, que serão botões, e ao serem clicadas, redirecionarão para a tela de descrição dos autores.
- SingleChildScrollView: Utilizada para permitir que a tela seja rolável e haja mais fileiras verticalmente.
- TextField: Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa.
- Icon: Utilizados em icones como a lupa da barra de pesquisa, setas usadas e outros elementos visuais da página.
- Container: Para agrupar elementos visuais, como os escritores e outros elementos.

Esses serão os widgets utilizados para permitir que os elementos visuais da tela sejam feitos de acordo com o protótipo.

Classes/Atributos/Métodos utilizados na tela: 
  
Classes: 
- Escritor (utilizando nome e imagem);

Atributos:
- Imagem, para representar a foto do escritor.
- Nome, para representar o nome do Escritor.

Métodos: 
- AtualizarImagem(), para representar a imagem do escritor.
- AtualizarNome(), pra atualizar o nome do escritor.

acima estão as classes, atributos e métodos utilizados nessa tela.


### Tela da Biografia dos Escritores

![image](https://github.com/user-attachments/assets/de42d2fc-fc19-4cc6-803a-44ae8f0600e2)

Essa tela tem como finalidade, apresentar a biografia, imagem e os principais livros escritos pelo escritor em destaque escolhido na página anterior.

Widgets utilizados: 

- Column: para alinhar a biografia, junto com a imagem, de maneira vertical.
- Row: para Alinhar as capas dos livros horizontalmente.
- listView: permite que a fileira seja mais longa, permitindo a rolagem da fileira de livros.
- Image: utilizada para definir a imagem que será utilizada na descrição do autor e nas capas do livro.
- Text: Utilizada em elementos como o titulo e a biografia.
- TextButton: utilizado nos botões em formato de texto presentes na barra de navegação superior.
- AppBar: Utilizada para a barra de navegação superior, com a logo do aplicativo, barra de pesquisa e botões para a navegação de tela.
- SingleChildScrollView: Utilizada para permitir que a tela seja rolável e haja mais texto verticalmente.
- TextField: Utiliza um campo para inserir o texto, usado no elemento da barra de pesquisa.
- Icon: Utilizados na lupa e outros elementos visuais da página.
- ElevatedButton: utilizado em botões com sombras, e será usado em elementos visuais como as capas de livros, que serão botões, e ao serem clicadas, redirecionarão para a tela de descrição dos livros.
- Container: Para agrupar elementos visuais, como os  textos e outros elementos.

Esses são os widgets utilizados para permitir que os elementos visuais da tela sejam feitos de acordo com o protótipo.

Classes/Atributos/Métodos utilizados na tela: 
  
Classes: 
- Escritor (utilizando os principais atributos);

Atributos:
- Imagem, para representar a foto do escritor.
- Nome, para representar o nome do Escritor.
- Biografia, para descrever a história do escritor.
- LivrosEscritos, que representam os livros que esse autor escreveu.

Métodos: 
- AtualizarImagem(), para representar a imagem do escritor.
- AtualizarNome(), pra atualizar o nome do escritor.
- AtualizarLivrosEscritos(), pra atualizar o nome do escritor.
- AtualizarBiografia(), pra atualizar o nome do escritor.

acima estão as classes, atributos e métodos utilizados nessa tela.

### Diagrama de Classe

![image](https://github.com/user-attachments/assets/ceff1128-8cba-4aab-bc1f-fc958a4f9d05)

Foram criadas 4 classes, com atributos representativos de cada tela, com informações versáteis e com várias telas, além de metodos uteis para o funcionamento do Aplicativo.













