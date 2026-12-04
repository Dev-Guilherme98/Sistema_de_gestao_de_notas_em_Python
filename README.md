# Sistema de Gestão de notas em Python

Comecei exibindo mensagens de boas-vindas e de instrução ao professor com a função print(). Após isso, solicitei o nome e a disciplina do docente, criei um dicionário vazio para guardar os alunos e organizei o restante do programa em 8 seções:

Seção 1: identificação do professor: utilizei a função print() para cumprimentar o usuário e explicar o uso do sistema. Em seguida, utilizei a função input() para receber o nome e a disciplina do professor, armazenados nas variáveis nome_docente e disciplina_docente. Por fim, exibi uma mensagem de boas-vindas personalizada com uma f-string, que permite inserir o valor das variáveis dentro do texto usando chaves {}.

Seção 2: informações da turma: utilizei input() para receber a turma e armazená-la na variável turma_sala.

Seção 3: criação do dicionário: declarei o dicionário vazio alunos, que armazenará todos os alunos cadastrados, tendo o nome do aluno como chave e seus dados (média e situação) como valor. Também exibi a instrução de que o professor deve digitar "sair" no nome do aluno para encerrar o cadastro, e usei "-" * 50 para imprimir uma linha separadora de 50 caracteres.

Seção 4: estrutura de repetição do cadastro: utilizei o laço while True, que se repete indefinidamente até que seja interrompido pelo comando break. A cada repetição, o programa solicita o nome de um novo aluno com input().

Seção 5: encerramento do cadastro: utilizei a estrutura if com o método lower(), que converte o texto digitado para letras minúsculas, permitindo que "sair", "SAIR" ou "Sair" sejam reconhecidos. Quando a condição é verdadeira, o comando break encerra o laço.

Seção 6: entrada das notas: utilizei input() junto com float() para receber as notas das atividades 1, 2 e 3 e a nota de recuperação, convertendo o texto digitado em número decimal. Cada nota é armazenada em sua respectiva variável: nota_1, nota_2, nota_3 e nota_recuperacao.

Seção 7: validação e cálculo das médias:

Validação: utilizei quatro estruturas if, uma para cada nota, que verificam se o valor é menor que 0 ou maior que 10 (operador or) e exibem a mensagem "Nota inválida!" caso seja. Vale observar que o programa apenas avisa o erro, mas segue com o cálculo mesmo assim.
Média das atividades: soma das três notas dividida por 3, armazenada em media_notas.
Média final: se media_notas for maior ou igual a 5, a média final é a própria média das atividades. Caso contrário, a nota da recuperação entra no cálculo: (media_notas + nota_recuperacao) / 2.
Arredondamento: utilizei round(media_final, 0) para arredondar a média final para um número inteiro, armazenado em media_arredondada.

Seção 8: situação, armazenamento e exibição dos resultados:

Situação: se media_final for maior que 4, o aluno é "Aprovado(a)!". Caso contrário, é "Reprovado(a)!".
Armazenamento: os dados são guardados no dicionário com alunos[nome_aluno] = {"media": ..., "situacao": ...}, sendo cada aluno associado a um dicionário interno com sua média e situação.
Exibição individual: utilizei print() com f-strings para mostrar a confirmação do cadastro, o nome do aluno, a média final e a situação.

Após o fim do laço, o programa exibe a lista final: primeiro o cabeçalho, com linhas de "=" * 50, o nome do professor, a disciplina e a turma. Em seguida, utilizei o laço for com o método alunos.items(), que percorre o dicionário e entrega, a cada repetição, o nome do aluno (aluno) e seus dados (dados), permitindo exibir a média e a situação de cada um com dados['media'] e dados['situacao']. Por fim, utilizei a função len() para mostrar o total de alunos cadastrados e exibi uma mensagem de agradecimento.
