PDS II – TP Final
Integrantes: Artur Diniz,
		Daniel Piçarro,
		Eduardo Ávila,
		Letícia Alvarenga



Introdução e Considerações Gerais:


O trabalho prático final da disciplina PDS II busca construir um sistema de doação e coleta de lixo, que permitiria a criação, atualização e exclusão de dados em tempo real segundo a vontades dos usuários. Essas opções se estendem tanto para a manipulação de tipos de lixos a serem transportados quanto para os detalhes dos perfis de cada usuário.
Algumas considerações práticas foram feitas e o grupo chegou ao consenso de implementar o código de tal forma que um usuário possa em dado momento somente coletar ou receber e também só possa fazer a ação escolhida com um tipo específico de lixo.


O tipo de estrutura de dados escolhida para organizar nosso trabalho foram mapas. Para tal, foram idealizados dois diferentes tipos. Um Mapa de Usuários que relaciona um ID específico, comum à toda a classe Usuário (static int), como chave no mapa, com os respectivos objetos da classe usuário, como valores no mapa: map < int, Usuario >. Outro Mapa Geral, que relaciona uma caracterização de um tipo de lixo, feita pelo nome a ele atribuído (string), como chave no mapa, com um vetor de vetores de inteiros, como valores do mapa: map < string, vector < vector <int> > >. A ideia do vetor de vetores é acoplar duas listas de inteiros à chave, sendo que essas listas seriam os Ids dos usuários associados ao tipo de lixo em questão, uma lista correspondendo a coletores e outra a doadores. Para padronizar as chaves que fazem referência aos tipos de lixo, há a transformação de qualquer texto de entrada em um texto de caracteres maiúsculos, através de uma função auxiliar também implementada.


Por fim, para que os detalhes da entrega do lixo possam ser armazenados, foram elaboradas duas classes, Endereco e Encontro. Os objetos do tipo Endereco são também CRUDS que podem ser manipulados pelo usuário, criando novos e atualizando existentes conforme as necessidades desses, enquanto os objetos do tipo Encontro são gerados pelo sistema e podem ser visualizados ou destruídos (cancelando o encontro) pelos usuários envolvidos, mas não ter seus dados livremente manipulados. Foi determinado pelo grupo que o Endereco de cada Encontro será determinado pela preferência do usuário buscado para troca, preferência essa que é um atributo da classe Usuario. 
 




Tratamento de Exceções:


O tratamento de exceções ocorreu nos momentos em que uma entrada de dados específica é esperada do usuário, de modo a garantir que o programa receba os argumentos necessários para seu funcionamento próprio. Quando perguntas que esperam respostas específicas, como “Digite D para se registrar como doador e C para se registrar como coletor” são feitas, a entrada de dados é posicionada dentro de um try, com a condicional de, se o conteúdo do buffer diferir dessas opções, um throw ocorrerá. A classe exceção foi implementada como tendo um único atributo de string, que consiste na mensagem de erro a ser exibida, e um método para que essa seja impressa na tela no caso de um catch identificar a existência de um lançamento.





Classe Endereco:


A classe encontro contém basicamente os argumentos necessários para armazenar os detalhes do local que faz referência, como em que cidade se situa, o nome do edifício para referência, tal como “CAD 3”, a rua e o número do endereço. As funções da classe têm como objetivo somente propiciar acesso a esses atributos privados, sendo métodos get_, bem como um construtor.




Classe Encontro:


A classe encontro possui também argumentos para guardar os detalhes específicos fornecidos por um usuário, sendo esses o dia e hora combinados para a troca de lixo, bem como um objeto da classe Endereco que descreve o local onde ocorrerá tal troca. Há também dois objetos do tipo Usuario, classe a ser discutida em documentação, que são os perfis do coletor e do doador envolvido no encontro da troca específica. 


Por fim, há dois booleanos um denominado “_deu_certo” e outro “_confirmado”, atributos esses que identificam a situação atual do objeto do tipo encontro, se ele foi confirmado pelos usuários para ocorrer conforme os detalhes solicitados e se ele ocorreu sem problemas.




Classe Usuario:


Cada objeto da classe Usuario corresponde ao perfil de um usuário do sistema de doação de lixo. Os atributos _nome e ID servem como identificadores para cada perfil, o primeiro servindo ao usuário e o segundo ao sistema, enquanto _lixo indica qual natureza de lixo reciclável o usuário tem interesse em trabalhar. O booleano is_doador é a identificação do caráter de atuação de cada usuário, sendo esse identificador passível de troca por uma função da classe, atualização. Por fim, o atributo endereço indica a preferência de local para realização de trocas de material reciclável e a o atributo lixo a determinação do lixo com o qual o usuário se envolve.


Seus métodos, além do construtor e de funções auxiliares, são as funções disponíveis para utilização dos usuários. As auxiliares são métodos get_ para cada atributo, uma função de transformação do texto de entrada em somente maiúsculas para padronização, conforme discutido, e uma de construção de mensagens contendo conselhos para armazenamento de qualquer tipo de lixo, que são oferecidos a cada usuário no momento que informam sua posse ou interesse de coletar algo de determinada natureza. 


Já nas funções disponíveis para utilização interativa, temos a criação de um novo login, na qual o sistema pergunta os dados essenciais e instancia um novo objeto a partir destes, uma função que permite a busca de outros usuários que mexam com o mesmo tipo de lixo que é de interesse do usuário logado, mas com intuito oposto (doar x coletar), a visualização da lista de encontros marcados até o momento, a atualização de dados referente ao cadastro, e por fim o cancelamento total da conta.


A busca é feita a partir do tipo de lixo já especificado como de interesse para o usuário. Essa preferência, armazenada na forma de uma string, é comparada com as chaves do Mapa Geral, até ser encontrada, e então o vetor associado, de coletores para usuários doadores e vice-versa, é obtido pelo sistema. De posse dos IDs daqueles que possuem o tipo de lixo buscado, o sistema percorre o Mapa de Usuários até encontra-los, e retorna então para aquele que buscou os dados para contato de cada usuário encontrado na busca.


A lista de encontros, acessada pela função Busca_Encontro, imprime os detalhes de cada encontro combinado pelo usuário, e oferece ainda opções para interação com esses encontros. Há sempre a opção de se voltar ao menu ou de se cancelar determinado encontro. Ainda, para o usuário que não foi o requisitante, há a opção de se confirmar a disponibilidade de comparecer no dia e horário requerido. Caso essa confirmação já tenha ocorrido, o usuário requisitante passa a ter disponível a função de confirmar que tudo ocorreu bem, assinalando o fim da interação.


A função de atualização permite a modificação dos dados no perfil de um usuário, desde a alteração de seu login por razões estéticas até a alteração de doador para coletor e quanto ao tipo de lixo com qual lida. Todas as alterações levam a imediatas atualizações dos mapas de controle, bem como de qualquer lista de encontros nos quais o usuário esteja envolvido. Há um método específico para a alteração das informações do usuário, como seu caráter de doador ou coletor, sendo essa Atualiza_infos, e outra para alterar o tipo de lixo com o qual se lida, sendo essa Atualiza_lixo.


A função de se cancelar a conta libera memória do sistema, além de deixa vago o ID pertencente previamente a esse usuário para que ele possa ser posteriormente reutilizado. Escolher essa opção cancela imediatamente todos os encontros acertados, se houver algum, e também atualiza os mapas de controle.
