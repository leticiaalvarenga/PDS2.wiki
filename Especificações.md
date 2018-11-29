1. Partimos do princípio que o usuário que está fazendo a busca é o mais interessado em coletar/doar e, portanto, ele que irá se deslocar até a localização indicada pelo doador/coletor.
2. Os usuários irão buscar somente pelo tipo de lixo que querem coletar/doar.
3. Pontos cruaciais (22/11/18)
- Dois mapas: "mapa dusuários" e "mapa geral".
Mapa de usuários <int, usuario>, esse "int" corresponde ao id dado a cada usuário no momento do cadastro, sendo ele uma variável estática, acrescentada toda vez que haja novo cadastro.

- Encontros: Apenas o requisitado pode confirmar e apenas o requisitante pode dizer que deu certo.

- Encontros serão outra classe distinta. Haverá um terceiro mapa <int, encontro>, onde o int vai ser uma variável estática , incrementada no momento em que o usuário escolhe para quem deseja doar/coletar (igual ao processo do id). Na hora da criação do objeto tipo encontro, nos devemos colocar o id tanto no requisitante quanto no requisitado.

- Todos os menus devem ter uma opção de retornar

-Atenção as fotos dos 2 quadros de fluxograma


- O primeiro vetor do vetor do mapa geral é relativo aos doadores. 
- No mapa geral, o primeiro é o doador (0) e o segundo, coletor (1)
4. "Mas não tinha que ter um CRUD dos lixos?" Sim, temos. Mesmo que implicitamente, os lixos são cadastrados, não como obejtos, mas como strings - onde cada uma tem sua especificação -, juntamente aos objetos dos usuários.



