![Don't Overflow](https://github.com/Os-fofos/Don-t-Overflow/assets/125095278/1a5cf6b8-c20a-4801-8db5-7deffaed2086)

<h2>Especificação do Cenário – Consumir curso</h2>
<h4>Link do protótipo do figma: <a href="https://www.figma.com/proto/cXUawjmL91U9HpF0kiaKIV/Projeto-de-Software---Don't-Overflow?node-id=1-2&mode=design&t=atUiqboi7qM3QiWr-1" target="_blank">Clique aqui!<br></br></a></h4>
<h3>Caso de Uso – Consumir curso - feito por Gustavo Garabetti</h3>

<table border="1">
  <tr>
    <th>Identificador</th>
    <td>UC001</td>
  </tr>
  <tr>
    <th>Nome</th>
    <td>Consumir curso</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th>Sumário</th>
    <td>O sistema deve permitir que os alunos consumam o conteúdo de um curso.</td>
  </tr>
  <tr>
    <th>Complexidade</th>
    <td>Baixa</td>
  </tr>
  <tr>
    <th>Regras de Negócio</th>
    <td>RN1, RN2</td>
  </tr>
  <tr>
    <th>Pré-condições</th>
    <td>1. O aluno deve estar logado no sistema.<br>2. O aluno deve ter realizado a inscrição no curso em questão.</td>
  </tr>
  <tr>
    <th>Pós-condição</th>
    <td>1. A conclusão das aulas/questões são registradas.<br>2. O percentual de pregresso do curso é atualizado.<br>3. Ao fim do curso, ele terá acesso a um certificado de conclusão.</td>
  </tr>
  <tr>
    <th>Pontos de Inclusão</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Pontos de Extensão</th>
    <td>-</td>
  </tr>
</table>
<h4>Fluxo Principal</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>1. O aluno acessa a página de cursos onde já se inscreveu.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2. O Sistema exibe a relação de cursos do aluno.</td>
  </tr>
  <tr>
    <td>3. O aluno acessa um curso onde ele já está inscrito.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>4. O Sistema busca progresso do aluno no curso.</td>
  </tr>
  <tr>
    <td></td>
    <td>5. O Sistema exibe a página do curso, incluindo porcentagem de conclusão e cronograma dos conteúdos.</td>
  </tr>
  <tr>
    <td>6. O aluno seleciona um conteúdo específico ou retoma a partir de onde ele parou no curso.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>7. O Sistema busca o conteúdo em questão e o exibe na tela.</td>
  </tr>
  <tr>
    <td>8. O aluno assiste a aula, lê o artigo ou resolve o questionário.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>9. O Sistema marca o conteúdo como feito no cronograma e atualiza o progresso do aluno no curso.</td>
  </tr>
  <tr>
    <td></td>
    <td>10. O Sistema direciona automaticamente o aluno para o próximo conteúdo, se houver.</td>
  </tr>
  <tr>
    <td></td>
    <td>11. Caso de Uso é encerrado.</td>
  </tr>
</table>

<h4>Fluxos alternativos</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>5.1.1 O aluno conclui o último conteúdo do curso. </td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>5.1.2 O sistema busca o conteúdo e exibe uma página de conclusão de curso.</td>
  </tr>
  <tr>
    <td></td>
    <td>5.1.3 O sistema fornece a opção de avaliar curso e recomenda cursos relacionados.</td>
  </tr>
  <tr>
    <td></td>
    <td>5.1.4 O caso de uso é encerrado.</td>
  </tr>
</table>

<h4>Fluxos de exceção</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>5.2.1 O aluno tentou concluir um conteúdo mas houve falha na conexão de internet.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>5.2.2 O sistema retorna a partir da última tarefa realizada pelo aluno.</td>
  </tr>
</table>

<h4>Regras de Negócio do Caso de Uso</h4>
<table border="1">
  <tr>
    <th>Número</th>
    <th>Regra de Negócio</th>
  </tr>
  <tr>
    <td>RN1</td>
    <td>O curso já deve estar completo e disponível para que um aluno possa se inscrever.</td>
  </tr>
  <tr>
    <td>RN2</td>
    <td>Os alunos só podem ter acesso ao certificado quando concluírem o curso.</td>
  </tr>
</table>

<h2>Especificação do Cenário – Inscrever-se num curso</h2>
<h4>Link do protótipo do figma: <a href="https://www.figma.com/file/vERtMUASZltFx8sPg5DXtR/Untitled?type=design&node-id=0%3A1&mode=design&t=rpby4s2Mze2Pwt6G-1" target="_blank">Clique aqui!<br></br></a></h4>
<h3>Caso de Uso – Inscrever-se num curso - feito por Felipe do Nascimento Fonseca</h3>

<table border="1">
  <tr>
    <th>Identificador</th>
    <td>UC002</td>
  </tr>
  <tr>
    <th>Nome</th>
    <td>Inscrever-se num curso</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th>Sumário</th>
    <td>O sistema deve permitir que os alunos se inscrevam em um curso para consumir posteriormente.</td>
  </tr>
  <tr>
    <th>Complexidade</th>
    <td>Baixa</td>
  </tr>
  <tr>
    <th>Regras de Negócio</th>
    <td>RN4, RN5</td>
  </tr>
  <tr>
    <th>Pré-condições</th>
    <td>
      1. Para se inscrever no curso o aluno deve estar logado<br>
      2. O aluno deve estar dentro da página do curso.<br>
      3. O aluno não pode estar inscrito no curso selecionado
    </td>
  </tr>
  <tr>
    <th>Pós-condição</th>
    <td>
        1. Curso adicionado a lista de cursos inscritos do Aluno.<br>
        2. Adiciona uma unidade a contagem de inscritos ao curso.
    </td>
  </tr>
  <tr>
    <th>Pontos de Inclusão</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Pontos de Extensão</th>
    <td>-</td>
  </tr>
</table>

<h4>Fluxo Principal</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>1. O usuário acessa a página de busca.</td>
    <td>2. O sistema exibirá uma página de cursos disponíveis.</td>
  </tr>
  <tr>
    <td>3. O usuário clica no icone de um curso.</td>
    <td>4. O sistema exibirá a página detalhada do curso selecionado.</td>
  </tr>
  <tr>
    <td>5. O usuário clica no botão de inscrever-se do curso.</td>
    <td>6. O sistema adicionará a lista de cursos inscritos do usuário o curso selecionado e exibirá uma página confirmando a inscrição.</td>
  </tr>
</table>

<h4>Fluxos alternativos</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>5.1. Usuário tenta se inscrever num curso já inscrito.</td>
    <td>5.2. Sistema retorna uma mensagem dizendo que o curso já foi inscrito anteriormente.</td>
  </tr>
  <tr>
    <td>4.1. Usuário clica no botão de avaliações do curso.</td>
    <td>4.2. Sistema exibe uma página com as avaliações do curso.</td>
  </tr>
</table>

<h4>Fluxos de exceção</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>5.1. tentou se inscrever no curso sem realizar login.</td>
    <td>5.2. O sistema retornará uma mensagem de erro ao usuário avisando da necessidade do login.</td>
  </tr>
  <tr>
    <td>5.3. O usuário tentou se inscrever no curso porém ele não está mais disponível</td>
    <td>5.4. O sistema retornará uma mensagem de erro ao usuário avisando que o curso está indisponível e o envia para a página inicial.</td>
  </tr>
</table>

<h4>Regras de Negócio do Caso de Uso</h4>
<table border="1">
  <tr>
    <th>Número</th>
    <th>Regra de Negócio</th>
  </tr>
  <tr>
    <td>RN4</td>
    <td>O aluno não pode estar inscrito no curso para se inscrever no mesmo</td>
  </tr>
  <tr>
    <td>RN5</td>
    <td>O curso já deve estar completo e disponível para que um aluno possa se inscrever.</td>
  </tr>
</table>


<h2>Especificação do Cenário – Buscar curso</h2>
<h3>Caso de Uso – Buscar curso - Feito por Wellington Fernandes Muniz de Jesus</h3>

<table border="1">
  <tr>
    <th>Identificador</th>
    <td>UC002</td>
  </tr>
  <tr>
    <th>Nome</th>
    <td>Buscar curso.</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Aluno.</td>
  </tr>
  <tr>
    <th>Sumário</th>
    <td>O sistema deve permitir que os alunos busquem um curso para consumir ou que já consomem.</td>
  </tr>
  <tr>
    <th>Complexidade</th>
    <td>Baixa</td>
  </tr>
  <tr>
    <th>Regras de Negócio</th>
    <td>Não pode ser feita busca vazia nem com caracteres inválidos.</td>
  </tr>
  <tr>
    <th>Pré-condições</th>
    <td>
      1. Para poder fazer o cancelamento direto pela tela de busca o aluno tem que estar logado.<br>
      2. Para conseguir consumir o curso o aluno têm que estar logado.
    </td>
  </tr>
  <tr>
    <th>Pós-condição</th>
    <td>
      1. Apresenta o curso que foi buscado.<br>
      2. Mostra ao usuário do site as características e conteúdo do curso procurado.<br>
      3. Apresenta diversos resultados semelhantes
    </td>
  </tr>
  <tr>
    <th>Pontos de Inclusão</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Pontos de Extensão</th>
    <td>-</td>
  </tr>
</table>

<h2>Fluxo Principal</h2>

<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>1. O usuário busca por um curso de interesse.</td>
    <td>2. Sistema apresenta ao usuário o curso buscado ou retorna nada(caso não possua o conteúdo da busca)</td>
  </tr>
  <tr>
    <td>3. Aluno pode decidir consumir o curso buscado ou não</td>
    <td>4. O sistema realiza o caso de uso “Consumir curso”</td>
  </tr>
  <tr>
    <td>6. Aluno pode cancelar a inscrição no curso buscado</td>
    <td>5. O sistema leva o aluno para a página do curso</td>
  </tr>
  <tr>
    <td></td>
    <td>7. O sistema realiza o caso de uso “Cancelar inscrição do curso”</td>
  </tr>
  <tr>
    <td></td>
    <td>8. O sistema apresenta uma tela de confirmação de cancelamento</td>
  </tr>
</table>

<h2>Fluxos alternativos:</h2>

<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>9. No Passo 3 e 5 o ator pode fazer a inscrição ou o cancelamento direto na tela de busca.</td>
    <td>10. O sistema oferece as duas opções ao passar o mouse sobre o curso buscado.</td>
  </tr>
</table>

<h2>Regras de Negócio Casos de Uso</h2>

<table border="1">
  <tr>
    <th>Número</th>
    <th>Regra de Negócio</th>
  </tr>
  <tr>
    <td>RN1</td>
    <td>Qualquer usuário do site pode fazer a busca de cursos.</td>
  </tr>
  <tr>
    <td>RN2</td>
    <td>O curso não precisa estar completo para fazer a busca.</td>
  </tr>
  <tr>
    <td>RN3</td>
    <td>O curso deve estar publicado.</td>
  </tr>
</table>

<h2>Especificação do Cenário – Cancelar Inscrição no curso</h2>
<h3>Caso de Uso – Buscar curso</h3>

<table border="1">
  <tr>
    <th>Identificador</th>
    <td>UC002</td>
  </tr>
  <tr>
    <th>Nome</th>
    <td>Cancelar inscrição no curso</td>
  </tr>
  <tr>
    <th>Atores</th>
    <td>Aluno</td>
  </tr>
  <tr>
    <th>Sumário</th>
    <td>O sistema deve permitir que os alunos façam o cancelamento da inscrição no curso.</td>
  </tr>
  <tr>
    <th>Complexidade</th>
    <td>Baixa</td>
  </tr>
  <tr>
    <th>Regras de Negócio</th>
    <td>O sistema não permite o cancelamento em cursos que o aluno não está inscrito.</td>
  </tr>
  <tr>
    <th>Pré-condições</th>
    <td>Para poder fazer o cancelamento do curso o aluno tem que estar logado.<br>O aluno só consegue fazer o cancelamento dos cursos que está inscrito.</td>
  </tr>
  <tr>
    <th>Pós-condição</th>
    <td>Cancela o curso desejado pelo aluno<br>Apresenta uma tela de confirmação do cancelamento do curso.</td>
  </tr>
  <tr>
    <th>Pontos de Inclusão</th>
    <td>-</td>
  </tr>
  <tr>
    <th>Pontos de Extensão</th>
    <td>-</td>
  </tr>
</table>

<h4>Fluxo Principal</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>O usuário busca por um curso para fazer o cancelamento.</td>
    <td>Sistema apresenta ao usuário o curso buscado ou retorna nada(caso não possua o conteúdo da busca)</td>
  </tr>
  <tr>
    <td>Aluno pode decidir cancelar o curso ou não.</td>
    <td>O sistema permite o aluno decidir se quer ou não cancelar o curso</td>
  </tr>
  <tr>
    <td>Aluno faz o cancelamento do curso.</td>
    <td>O sistema realiza o caso de uso “Cancelar inscrição do curso”<br>O sistema apresenta uma tela de confirmação de cancelamento, e retorna a tela com a opção de se inscrever.</td>
  </tr>
</table>

<h4>Fluxos alternativos</h4>
<table border="1">
  <tr>
    <th>Fluxo Alternativo – Passo 4 - condição</th>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td></td>
    <td>Se estiver logado e inscrito, o aluno pode fazer o cancelamento do curso</td>
    <td>O sistema irá apresentar a confirmação de cancelamento</td>
  </tr>
</table>

<h4>Regras de Negócio Casos de Uso</h4>
<table border="1">
  <tr>
    <th>Número</th>
    <th>Regra de Negócio</th>
  </tr>
  <tr>
    <td>RN1</td>
    <td>O aluno deve estar logado para fazer o cancelamento do curso.</td>
  </tr>
  <tr>
    <td>RN2</td>
    <td>O sistema deve apresentar uma tela de confirmação de cancelamento</td>
  </tr>
  <tr>
    <td>RN3</td>
    <td>O curso deve estar publicado.</td>
  </tr>
</table>

<h4>Link do protótipo do figma: <a href="https://www.figma.com/file/cQEBVB4ekDc48AasTSia1S/Projeto-de-Software---Don't-Overflow---Busca-Curso?type=design&node-id=0%3A1&mode=design&t=bVEdYFUSbND126CC-1" target="_blank">Clique aqui!</a></h4>



