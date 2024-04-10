![Don't Overflow](https://github.com/Os-fofos/Don-t-Overflow/assets/125095278/7a3cc166-0ddb-4cad-ba66-f88e4a951237)

<h2>Especificação do Cenário – Consumir curso</h2>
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
    <td>RN1, RN2, RN3</td>
  </tr>
  <tr>
    <th>Pré-condições</th>
    <td>1. O aluno deve estar logado no sistema.<br>2. O aluno deve ter realizado a inscrição no curso em questão.</td>
  </tr>
  <tr>
    <th>Pós-condição</th>
    <td>1. O aluno vai prosseguir com seu aprendizado na plataforma.<br>2. Ao fim do curso, ele terá acesso a um certificado de conclusão.</td>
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
    <td>1. O aluno acessa um curso onde ele já está inscrito.</td>
    <td>2. O Sistema exibe a página do curso, incluindo o cronograma dos conteúdos.</td>
  </tr>
  <tr>
    <td>3. O aluno seleciona uma aula específica ou retoma a partir de onde ele parou no curso.</td>
    <td>4. O Sistema carrega o conteúdo em questão e o exibe.</td>
  </tr>
  <tr>
    <td>5. O aluno assiste a aula, lê o artigo ou resolve o questionário.</td>
    <td>6. O Sistema marca o conteúdo como feito no cronograma e direciona automaticamente o aluno para o próximo conteúdo.</td>
  </tr>
  <tr>
    <td>7. Caso de Uso é encerrado.</td>
    <td></td>
  </tr>
</table>

<h4>Fluxos alternativos</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>5. Ao completar o último conteúdo do curso, o usuário é direcionado a uma página de conclusão.</td>
    <td>6. O sistema fornece a opção de gerar o certificado de conclusão do curso, a opção de avaliar curso e recomendar cursos relacionados.</td>
  </tr>
</table>

<h4>Fluxos de exceção</h4>
<table border="1">
  <tr>
    <th>Ações do Ator</th>
    <th>Ações do Sistema</th>
  </tr>
  <tr>
    <td>5. O aluno tentou concluir um conteúdo mas houve falha na conexão de internet.</td>
    <td>6. O sistema retorna a partir da última tarefa realizada pelo aluno.</td>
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
    <td>Somente alunos inscritos num curso podem consumi-lo.</td>
  </tr>
  <tr>
    <td>RN2</td>
    <td>O curso já deve estar completo e disponível para que um aluno possa se inscrever.</td>
  </tr>
  <tr>
    <td>RN3</td>
    <td>Os alunos só podem ter acesso ao certificado assim que concluírem o curso.</td>
  </tr>
</table>