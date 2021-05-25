## O intuito desse manual é facilitar o desenvolvimento de domínios, tabelas, colunas e formulários.

## DOMÍNIO
Criar um domínio é o primeiro passo que deve ser realizado antes de ser criado um formulário, sendo assim ele deve ser definido como uma base do que será aceito dentro do campo inserido em determinado formulário.<br/>

Para acessar a tela de domínios você deve seguir os seguintes passos representados na foto ao lado em que se encontra o menu, ele também é encontrado no canto esquerdo da tela do sistema.<br/>
1. Administrativo > 2. Formulários > 3. Domínios<br/>

![1.png](https://i.postimg.cc/ncR47WJM/1.png)

Após clicar na opção Domínios uma tela será aberta conforme a imagem abaixo:<br/>

![2.png](https://i.postimg.cc/MTSVq2y3/2.png)

Dentro dessa tela se encontra seis opções na qual o usuário pode interagir, seja para criar um domínio, exportar para uma planilha ou para um arquivo PDF, realizar alguma consulta de domínios através da aba de filtros e editar ou excluir determinado domínio.<br/>

1. Inserir – Essa opção permite inserir um novo domínio.<br/>
2. Excel – Exporta os domínios para uma planilha em Excel conforme se encontram na grid da tela.<br/>
3. PDF – Exporta os domínios para um arquivo PDF conforme se encontram na grid da tela.<br/>
4. Filtrar – Local onde é possível realizar a busca de determinado domínio descrevendo informações dele como no caso o nome.<br/>
5. Editar – Quando clicado no ícone que possui um formato de lápis será aberta uma nova tela na qual é possível editar as configurações realizadas dentro desse domínio.<br/>
6. Excluir – Para que você consiga excluir um determinado domínio, será necessário clicar no ícone com o formato de um X, uma nova tela será aberta informando os dados desse domínio e pedindo para você confirmar a exclusão dele.<br/>

![3.png](https://i.postimg.cc/7hPzJ3tg/3.png)

## INSERIR UM NOVO DOMÍNIO
Após clicar na opção inserir será aberta uma nova tela para inserir os dados do domínio que será criado, nessa tela se encontra a opção **Geral** na qual devem ser colocadas as informações referentes ao domínio que deseja criar e a opção de **Validações** que é usada para adicionar qualquer expressão que retorne um erro quando a expressão não retornar um valor verdadeiro.<br/>
### GERAL<br/>

![6.png](https://i.postimg.cc/P5CmMMXy/6.png)

1. Nome: Nesse campo deve ser informado um nome para o domínio.<br/>
2. Tipo: Nessa opção deve ser selecionado um tipo de dados em que esse domínio irá possuir, no momento são 20 tipos de dados disponíveis para uso no sistema:<br/>


| Tipo de dados  |  Tipo de dados  | Tipo de dados  |  Tipo de dados  | Tipo de dados  
| -------- | -------- | -------- | -------- |--------  |
|  Numérico |  Texto   | Data |  Hora   | Data e hora | 
| Combo | Radio |  Prompt |  Check | Upload |
| Máscara | Memorando | Autonumerado | Line| Editor |
| Comentário | Partes|  IPTU  |  CMC  |  INCRA  |

### VALIDAÇÕES<br/>
1. Expressão regular.<br/>
2. Mensagem de erro.<br/>
3. Expressão de validação.<br/>
4. Mensagem de erro.<br/>
5. Confirmar.<br/>

![5.png](https://i.postimg.cc/JhJZf4BB/5.png)

### TIPO DE DADO NUMÉRICO

Esse tipo de dado é usado quando o campo que será inserido no formulário receba algum valor numérico.

1. Tamanho: Dentro desse campo deve ser informado qual tamanho máximo de caracteres que será aceito por campos que possuírem esse domínio.<br/>
2. Decimais: Deve ser definido até quantas casas decimais o valor numérico pode possuir.<br/>
3. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.<br/>
4. Valor inicial é uma expressão: Caso queira inserir um valor inicial no qual seja uma expressão, marque essa opção e informe a expressão dentro do campo “Valor inicial”. Ex: new Date().toLocaleString(), essa expressão vai exibir a data e horário atual em que o formulário foi aberto.<br/>
5. Valor inicial: Local onde deve ser informado um valor no qual os campos que possuírem esse domínio irão receber no momento em que o formulário fosse executado.<br/>
6. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.<br/>
7. Confirmar e salvar domínio.<br/>

![7.png](https://i.postimg.cc/fLfXb2Cz/7.png)

### TIPO DE DADO TEXTO
Esse tipo de dado é usado quando o campo que será inserido no formulário receba algum valor no formato de texto.

1. Tamanho: Dentro desse campo deve ser informado qual tamanho máximo de caracteres que será aceito por campos que possuírem esse domínio.
2. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
3. Valor inicial é uma expressão: Caso queira inserir um valor inicial no qual seja uma expressão, marque essa opção e informe a expressão dentro do campo “Valor inicial”. Ex: new Date().toLocaleString(), essa expressão vai exibir a data e horário atual em que o formulário foi aberto.
4. Valor inicial: Local onde deve ser informado um valor no qual os campos que possuírem esse domínio irão receber no momento em que o formulário fosse executado.
5. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
6. Confirmar e salvar domínio.

![8.png](https://i.postimg.cc/hvCdLXNN/8.png)

### TIPO DE DADO DATA

Esse tipo de dado é usado quando o campo que será inserido no formulário receba algum valor no formato de data.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Tipo valor inicial: Essa opção é usada para definir um valor em que aparecerá no campo que possuir esse domínio, assim que o formulário for aberto será mostrado no campo o valor definido dentro do domínio.
Os valores que podem ser definidos são:
* Hoje – Inicia o campo com a data do dia que o formulário for aberto.
* Ontem – Inicia o campo com a data do dia anterior em que o formulário for aberto.
* Amanhã – Inicia o campo com a data do dia seguinte em que o formulário for aberto.
* Primeiro dia do mês – Inicia o campo com a data do primeiro dia do mês em que o formulário for aberto.
* Último dia do mês – Inicia o campo com a data do último dia do mês em que o formulário for aberto.
* Específico – Inicia o campo na abertura do formulário com a data definida dentro do domínio.
* Calculado – Essa opção permite informar um operador no qual definirá se os dias informados serão somados ou reduzidos da data atual em que o formulário for aberto.
3. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
4. Confirmar e salvar domínio.

![9.png](https://i.postimg.cc/wTvJ6kmz/9.png)

### TIPO DE DADO HORA

Esse tipo de dado é usado quando o campo que será inserido no formulário receba algum valor no formato de hora.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
3. Confirmar e salvar domínio.

![10.png](https://i.postimg.cc/xjgMDZqg/10.png)

### TIPO DE DADO DATA E HORA

Esse tipo de dado é usado quando o campo que será inserido no formulário receba algum valor no formato de data e hora.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
3. Confirmar e salvar domínio.

![11.png](https://i.postimg.cc/RVDtqn7H/11.png)

### TIPO DE DADO COMBO

Esse tipo de dado é usado para que o campo que será inserido no formulário possua os valores de seleção conforme no provedor inserido no domínio.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Valor inicial: Nesse campo é possível definir um valor em que será iniciado no combo assim que o formulário for aberto.
3. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
4. Opção vazia: Ao marcar essa opção o combo que será mostrado no formulário iniciará com um valor vazio, no caso um “Selecione”.
5. Tipo de provedor:
* Fixo: Permite informar o valor que aparecerá no combo, para isso deve ser informado um código e sua descrição, Ex: Código – NOME / Descrição – Nome.
* Banco de dados: Busca os valores que se encontram no banco de dados, para realizar essa busca deve ser informada a conexão, os códigos Sqls necessários, o campo código e o campo descrição.
* Webservice: Busca os valores que se encontram em um determinado webservice , deve ser informada a conexão, o método do mesmo e sua Url.
6. Confirmar e salvar domínio.

![12.png](https://i.postimg.cc/Y9MGTNHJ/12.png)

### TIPO DE DADO RADIO

Esse tipo de dado é usado para que o campo que será inserido no formulário possua os valores os valores de seleção no formato de botões, os valores serão conforme no provedor inserido no domínio.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
3. Opção vazia: Ao marcar essa opção o combo que será mostrado no formulário iniciará com um valor vazio, no caso um “Selecione”.
4. Tipo de provedor:
* Fixo: Permite informar o valor que aparecerá no campo, para isso deve ser informado um código e sua descrição, Ex: Código – NOME / Descrição – Nome.
* Banco de dados: Busca os valores que se encontram no banco de dados, para realizar essa busca deve ser informada a conexão, os códigos Sqls necessários, o campo código e o campo descrição.
* Webservice: Busca os valores que se encontram em um determinado webservice , deve ser informada a conexão, o método do mesmo e sua Url.
5. Confirmar e salvar domínio.

![13.png](https://i.postimg.cc/zfmRFZPD/13.png)

### TIPO DE DADO PROMPT

Esse tipo de dado é usado para que o campo que será inserido no formulário possua os valores de seleção dentro de um prompt, os valores serão conforme no provedor inserido no domínio.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
3. Tipo de provedor:
* Fixo: Permite informar o valor que aparecerá no prompt, para isso deve ser informado um código e sua descrição, Ex: Código – NOME / Descrição – Nome.
* Banco de dados: Busca os valores que se encontram no banco de dados, para realizar essa busca deve ser informada a conexão, os códigos Sqls necessários, o campo código e o campo descrição.
* Webservice: Busca os valores que se encontram em um determinado webservice , deve ser informada a conexão, o método do mesmo e sua Url.
4. Código do domínio que será criado.
5. Confirmar e salvar domínio.

![14.png](https://i.postimg.cc/jjzn8gGH/14.png)

### TIPO DE DADO CHECK

Esse tipo de dado é usado para que o campo que será inserido no formulário possua os valores de seleção dentro de um prompt, os valores serão conforme no provedor inserido no domínio.

1. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
2. Confirmar e salvar domínio.

![15.png](https://i.postimg.cc/Vk0CtLgH/15.png)

### TIPO DE DADO UPLOAD

Esse tipo de dado é usado para permitir que seja inserido algum arquivo dentro do campo que usar esse domínio.

1. Tipos: Essa tela mostra alguns tipos de arquivos que podem ser aceitos no Upload de determinado arquivo no campo, para que seja aceito um tipo de arquivo deverá ser selecionado qual arquivo você deseja que o usuário consiga inserir no campo.
2. Publicar: Quando marcada essa opção, o arquivo que foi realizado o upload será publicado na pasta digital do processo.
3. Tamanho máximo do arquivo em MB: Permite você definir qual será o tamanho máximo do arquivo que será carregado para dentro do campo.
4. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
5. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
6. Confirmar e salvar domínio.

![16.png](https://i.postimg.cc/KzfkbKc4/16.png)

### TIPO DE DADO MÁSCARA

Esse tipo de dado é usado quando o campo que será inserido no formulário receba algum valor no formato em que foi definido no domínio.

1. Máscara: É uma cadeia de caracteres que indica o formato de valores de entrada válidos, para definir um determinado formato deve ser inserido “#” como se fosse as posições dos caracteres que vão ser inseridos no campo, exemplo: CEP: 99999-999 / #####-###.
2. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
3. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
4. Confirmar e salvar domínio.

![17.png](https://i.postimg.cc/L5sq8HhD/17.png)

### TIPO DE DADO MEMORANDO

Esse tipo de dado é usado quando o campo que será inserido no formulário possua um formato de memorando, no qual permite inserir mensagens de textos ou outros caracteres.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que possuir esse domínio automaticamente será obrigatório possuírem algum valor, também é possível inserir uma condição extra para que o campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário que usarem esse domínio serão apenas visíveis para o usuário sem permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
3. Confirmar e salvar domínio.

![18.png](https://i.postimg.cc/x8FXkWz2/18.png)

### TIPO DE DADO AUTONUMERADO

Esse tipo de dado é usado para que o campo que será inserido no
formulário seja auto numerado conforme a execução do formulário.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que
possuir esse domínio automaticamente será obrigatório possuírem
algum valor, também é possível inserir uma condição extra para que o
campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário
que usarem esse domínio serão apenas visíveis para o usuário sem
permitir que ele consiga inserir ou alterar algum valor dentro do
mesmo.
3. Confirmar e salvar domínio.

![19.png](https://i.postimg.cc/9FrR3F6F/19.png)

### TIPO DE DADO LINE

Esse tipo de dado é usado para que o campo que será inserido no
formulário possua o formato de uma linha.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que
possuir esse domínio automaticamente será obrigatório possuírem
algum valor, também é possível inserir uma condição extra para que o
campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário
que usarem esse domínio serão apenas visíveis para o usuário sem
permitir que ele consiga inserir ou alterar algum valor dentro do
mesmo.
3. Confirmar e salvar domínio.

![20.png](https://i.postimg.cc/tRrZmVmM/20.png)

### TIPO DE DADO EDITOR

Esse tipo de dado é usado para que o campo que será inserido no formulário seja um editor de texto, no qual o usuário consegue editar a
formatação do texto em que será inserido dentro do campo.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que
possuir esse domínio automaticamente será obrigatório possuírem
algum valor, também é possível inserir uma condição extra para que o
campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário
que usarem esse domínio serão apenas visíveis para o usuário sem
permitir que ele consiga inserir ou alterar algum valor dentro do
mesmo.
3. Confirmar e salvar domínio.

![21.png](https://i.postimg.cc/jSfD53qp/21.png)

### TIPO DE DADO COMENTÁRIO

Esse tipo de dado é usado para que o campo que será inserido no formulário seja somente um comentário que foi inserido nas propriedades
do campo.

1. Obrigatório: Quando essa opção for selecionada, qualquer campo que
possuir esse domínio automaticamente será obrigatório possuírem
algum valor, também é possível inserir uma condição extra para que o
campo seja obrigatório ou não.
2. Somente leitura: Após marcar essa opção os campos do formulário
que usarem esse domínio serão apenas visíveis para o usuário sem
permitir que ele consiga inserir ou alterar algum valor dentro do
mesmo.
3. Confirmar e salvar domínio.

![22.png](https://i.postimg.cc/c42KdGW7/22.png)

### TIPO DE DADO PARTES

Esse tipo de dados é usado em campos que vão permitir realizar o cadastro
de pessoas que não são cadastrados no sistema.

1. Tipos:
* Cidadão – Essa opção permite criar um cadastro de uma pessoa
como usuário cidadão, para isso basta informar o CPF dentro do campo
que possuir esse domínio.
* Empresa – Essa opção permite criar um cadastro de uma empresa,
para isso basta informar o CNPJ dentro do campo que possuir esse
domínio.
* Servidor – Essa opção permite criar um cadastro de uma pessoa
como usuário servidor, para isso basta informar o CPF dentro do campo
que possuir esse domínio.
2. Obrigatório: Quando essa opção for selecionada, qualquer campo que
possuir esse domínio automaticamente será obrigatório possuírem
algum valor, também é possível inserir uma condição extra para que o
campo seja obrigatório ou não.
3. Somente leitura: Após marcar essa opção os campos do formulário
que usarem esse domínio serão apenas visíveis para o usuário sem
permitir que ele consiga inserir ou alterar algum valor dentro do mesmo.
4. Confirmar e salvar domínio.

![Dom-Partes.png](https://i.postimg.cc/QNgGwTsD/Dom-Partes.png)

### TIPO DE DADO IPTU

O campo de IPTU contém uma máscara intrínseca limitando-o a 18 dígitos e
mostrará um prompt para busca de número de IPTU, caso o preenchedor do
formulário seja um servidor público (ou administrador do sistema), similar à
criação de processo genérica.

![Tipo-Dado-IPTU.png](https://i.postimg.cc/Sx5KS8zt/Tipo-Dado-IPTU.png)

### TIPO DE DADO CMC

O campo de CMC terá um prompt com a mesma funcionalidade do campo de IPTU e regras
de visualização, sendo sua máscara de 6 dígitos.

![Tipo-Dado-CMC.png](https://i.postimg.cc/CLc129M0/Tipo-Dado-CMC.png)

### TIPO DE DADO INCRA

O campo Incra tem somente uma máscara de 13 dígitos, sem prompt adicional.

![Tipo-Dado-Incra.png](https://i.postimg.cc/cL6HGT6n/Tipo-Dado-Incra.png)


## TABELAS

Uma tabela é um conjunto de dados dispostos em número infinito de colunas e
número ilimitado de linhas, ela é usada dentro de um formulário dinâmico para que
seja possível realizar interação de usuário e sistema.

Após ter criado um domínio é que você poderá criar uma tabela seguindo os seguintes passos:

Para acessar a tela de tabelas você deve seguir os seguintes
passos representados na foto ao lado em que se encontra o
menu, ele também é encontrado no canto esquerdo da tela do
sistema.

1. Administrativo > 2. Formulários > 3. Tabelas

![23.png](https://i.postimg.cc/d0mDR7yn/23.png)

Após clicar na opção Tabelas uma tela será aberta conforme a imagem abaixo:

![24.png](https://i.postimg.cc/fTtL2qdV/24.png)

Dentro dessa tela se encontra sete opções na qual o usuário pode interagir, seja para
criar uma tabela, inserir uma coluna, exportar para uma planilha ou para um arquivo
PDF, realizar alguma consulta de tabela através da aba de filtros e editar ou excluir
determinada tabela.

1. Inserir – Essa opção permite inserir uma nova tabela.
2. Excel – Permite exportar as tabelas para uma planilha em Excel conforme se
encontram na grid da tela.
3. PDF – Permite exportar as tabelas para um arquivo PDF conforme se
encontram na grid da tela.
4. Filtrar – Local onde é possível realizar a busca de determinada tabela
descrevendo informações dela como no caso o nome.
5. Editar – Quando clicado no ícone que possui um formato de lápis será aberta
uma nova tela na qual é possível editar as configurações realizadas dentro
dessa tabela.
6. Excluir – Para que você consiga excluir uma determinada tabela, será
necessário clicar no ícone com o formato de um X, uma nova tela será aberta
informando os dados dessa tabela e pedindo para você confirmar a exclusão
dela.
7. Colunas – Clicando nessa opção você será redirecionado para a tela de
colunas.

![25.png](https://i.postimg.cc/4yM34VD4/25.png)

## INSERIR UMA NOVA TABELA

Após clicar na opção inserir será aberta uma nova tela para inserir os dados da tabela
que será criada, nessa tela se encontra um campo Nome na qual deve ser informado
um nome para essa tabela e um campo Código no qual deve ser informado o código
da tabela, por padrão o código da tabela se baseia no nome, mas é possível mudá-lo.

Após informar o nome e o código clique em confirmar para criar a tabela, exemplo:

![26.png](https://i.postimg.cc/j5x2Ms6T/26.png)

Após a tabela ser criada você pode acessar a tela de colunas seguindo a seguinte
etapa:

1. Selecione a opção **colunas** para ser redirecionado para a tela de colunas.

![27.png](https://i.postimg.cc/vmdc67cc/27.png)

## COLUNAS

As colunas são consideradas os campos da tabela, elas caracterizam os tipos de
dados que deverão constar na tabela.

Dentro dessa tela se encontra seis opções na qual o usuário pode interagir, seja para criar uma coluna, exportar para uma planilha ou para um arquivo PDF, realizar alguma consulta de coluna através da aba de filtros e editar ou excluir determinada coluna.

1. Inserir – Essa opção permite inserir uma nova coluna.
2. Excel – Exporta as colunas para uma planilha em Excel conforme se
encontram na grid da tela.
3. PDF – Exporta as colunas para um arquivo PDF conforme se encontram na
grid da tela.
4. Filtrar – Local onde é possível realizar a busca de determinada coluna
descrevendo informações dela como no caso o nome.
5. Editar – Quando clicado no ícone que possui um formato de lápis será aberta
uma nova tela na qual é possível editar as configurações realizadas dentro
dessa coluna.
6. Excluir – Para que você consiga excluir uma determinada coluna, será
necessário clicar no ícone com o formato de um X, uma nova tela será aberta
informando os dados dessa coluna e pedindo para você confirmar a exclusão
dela.

![28.png](https://i.postimg.cc/FRTRq2GL/28.png)

## INSERIR UMA NOVA COLUNA

Após clicar na opção inserir será aberta uma nova tela para inserir os dados da coluna
que será criada, possuindo então três campos para que sejam preenchidos:

1. Nome da coluna.
2. Domínio: Deve ser selecionado um domínio que foi criado na tela de domínios.
3. Código: Nesse campo deve ser informado o código da coluna, por padrão o
código da coluna se baseia no nome, mas é possível mudá-lo.
Exemplo: Nome: Teste / Código: TESTE.
4. Após informar o nome, o domínio e o código clique em confirmar para criar a
coluna.

![29.png](https://i.postimg.cc/L5hXMN00/29.png)

## FORMULÁRIO

Depois de criar domínios, tabelas e colunas é que você conseguirá criar formulários, um formulário é um documento pré-impresso onde são preenchidos os dados e informações nos campos presentes na tela, esses dados preenchidos permitem a formalização das comunicações, o registro e o controle das atividades das organizações.

Para acessar a tela de formulários você deve seguir os seguintes passos representados na foto ao lado em que se encontra o menu, ele também é encontrado no canto esquerdo da tela do sistema.
1. Administrativo > 2. Formulários > 3. Formulários

![30.png](https://i.postimg.cc/L405VFJd/30.png)

Após clicar na opção Formulários uma tela será aberta conforme a imagem abaixo: 

![31.png](https://i.postimg.cc/pTLVDsxX/31.png)

Dentro dessa tela se encontra nove opções na qual o usuário pode interagir, seja para criar um formulário, exportar para uma planilha ou para um arquivo PDF, importar algum formulário, realizar alguma consulta de formulários através da aba de filtros, editar ou excluir determinado formulário, verificar as versões e até mesmo copiar determinado formulário.

1. Inserir – Essa opção permite inserir um novo formulário.
2. Excel – Permite exportar os formulários para uma planilha em Excel conforme
se encontram na grid da tela.
3. PDF – Permite exportar os formulários para um arquivo PDF conforme se
encontram na grid da tela.
4. Importar – Essa opção permite importar um formulário para dentro do sistema.
5. Filtrar – Local onde é possível realizar a busca de determinado formulário
descrevendo informações dele como no caso o nome.
6. Editar – Quando clicado no ícone que possui um formato de lápis será aberta
uma nova tela na qual é possível editar as configurações realizadas dentro
desse formulário.
7. Excluir – Para que você consiga excluir um determinado formulário, será
necessário clicar no ícone com o formato de um X, uma nova tela será aberta
informando os dados desse formulário e pedindo para você confirmar a
exclusão dele.
8. Clique na opção Versões para ser redirecionado para a tela de versão do
formulário.
9. Copiar – Essa opção permite copiar determinado formulário, sendo assim
duplicando o mesmo, porém no momento essa função se encontra
desabilitada.

![32.png](https://i.postimg.cc/TwNdQnYj/32.png)

## INSERIR UM FORMULÁRIO

Após clicar na opção inserir será aberta uma nova tela para inserir os dados do formulário que será criado, nessa tela se encontra um campo Nome na qual deve ser informado um nome para esse formulário e um campo Código no qual deve ser informado o código do formulário, por padrão o código do formulário se baseia no nome, mas é possível mudá-lo.

Após informar o nome e o código clique em confirmar para criar o formulário, exemplo:

![33.png](https://i.postimg.cc/kX05kNNf/33.png)

Após o formulário ser criado você pode acessar a tela de versões seguindo a seguinte etapa:
1. Selecione a opção **versões** para ser redirecionado para a tela de versões.

![34.png](https://i.postimg.cc/CxbKYZmY/34.png)

## VERSÃO DO FORMULÁRIO

A tela de versão é o local onde permite você criar diversos modelos de formulários para que um desses modelos seja executado dentro de uma determinada atividade do processo.

Dentro dessa tela se encontra nove opções na qual o usuário pode interagir, seja para criar uma versão do formulário, modificar algumas informações gerais dessa versão, exportar para uma planilha ou para um arquivo PDF, filtrar a versão por data e hora de inclusão, editar a versão, executá-la, importar alguma versão do formulário e até mesmo exportá-la.

1. Inserir – Essa opção permite inserir uma nova versão do formulário.
2. Modifica – Quando for necessário alterar alguma informação geral da versão
de formulário.
3. Excel – Exporta as versões dos formulários para uma planilha em Excel
conforme se encontram na grid da tela.
4. PDF – Exporta as versões dos formulários para um arquivo PDF conforme se
encontram na grid da tela.
5. Filtrar – Local onde é possível realizar a busca de determinada versão do
formulário filtrando então pela data e período de inclusão.
6. Editar – Essa opção abrirá uma nova tela para que o usuário consiga
desenvolver o formulário adicionando campos e grids dentro dele.
7. Caso queira realizar um teste para verificar a execução da versão do formulário
clique na opção Executar, será aberta uma nova tela com o formulário para
você testar o funcionamento dele.
8. Quando você quiser importar uma versão do formulário para dentro do sistema
clique em Importar, selecione o arquivo e confirme para que seja importada a
versão desejada.
9. É possível também salvar uma versão do formulário baixando ela, para isso
você deve clicar em Exportar.

![35.png](https://i.postimg.cc/hGrPzHk5/35.png)

## INSERIR VERSÃO DO FORMULÁRIO

Ao clicar nessa opção uma nova tela será aberta permitindo inserir algumas informações gerais da versão do formulário, como por exemplo:
1. Qual tabela ele vai se basear.
2. Código da versão do formulário.
3. Tipo de formulário se é interno (que se encontra dentro do sistema) ou externo
(necessário informar URL do formulário externo).
4. Confirmar para inserir versão de formulário.

![36.png](https://i.postimg.cc/g0d20YTh/36.png)

## EDITAR VERSÃO DO FORMULÁRIO

Nessa tela é onde será criado o formulário para que o usuário consiga interagir com o sistema, além de adicionar campos dentro do formulário é possível também definir funções para alterar o funcionamento de determinados campos.

Dentro dessa tela se encontram oito ações que você pode realizar na criação do formulário, duas abas fixas que podem ser acessadas na execução ou edição do formulário e o botão de confirmar para salvar as alterações realizadas no mesmo.

Veja todas as opções abaixo:
1. Adicionar campo: Esta opção é usada para adicionar um campo no formulário.
2. Adicionar aba: Ao clicar nesse botão será criada uma nova aba caso queira
adicionar campos em abas separadas.
3. Adicionar Grid: Esta opção é usada para adicionar uma grid dentro do formulário.
4. Mover aba para esquerda: Muda a posição da aba aberta para a esquerda.
5. Mover aba para direita: Muda a posição da aba aberta para a direita.
6. Remover aba: Remove a aba aberta.
7. Mudar nome da aba: Permite mudar o nome da aba aberta.
8. Propriedades: Dentro das propriedades é que são configuradas as funções que serão executadas junto com a abertura do formulário.
9. Despacho: Clique nessa opção quando for necessário consultar alguma informação referente ao processo em que está sendo executado esse formulário.
10. Anexos: Após clicar nessa opção uma aba será aberto com as opções de
adicionar arquivos, iniciar um upload ou cancelar upload.
11. Confirmar e salvar versão do formulário.

![37.png](https://i.postimg.cc/brGz5ds7/37.png)

## ADICIONAR CAMPO NO FORMULÁRIO

Após clicar na opção Adicionar campo será aberta uma nova tela com duas abas,
uma aba geral e outra de eventos.

### GERAL

Na aba geral é onde você deve informar obrigatoriamente a coluna e o nome do campo, os demais campos presentes nessa tela você só vai preenchê-los
conforme a sua necessidade de funcionamento do campo.

Se você está adicionando um campo dentro de uma grid, um campo a mais será visível nessa tela, que no caso seria um checkbox para saber se você
deseja que o campo apareça ou não na grid.

***

1. Deve ser selecionado uma das colunas que foram criadas na tabela em que o formulário está sendo baseado.

![38-Copia-1.png](https://i.postimg.cc/wMr8Qnnk/38-Copia-1.png)

***

2. Nome do campo que está sendo criado.

![38-Copia-2.png](https://i.postimg.cc/HWvgm7j7/38-Copia-2.png)

***

3. É um tipo de variável que permite armazenar algum dado para ser usado em outra parte do processo.

![38-Copia-3.png](https://i.postimg.cc/QxRZ9GQ8/38-Copia-3.png)

***

4. Essa opção deve ser marcada quando relevant data for armazenar mais de um valor.

![38-Copia-4.png](https://i.postimg.cc/gkwP2k6t/38-Copia-4.png)

***

5. Dentro desse campo deve ser informado o relevant data de fluxo, nesse caso vai gravar o ID do documento nesse relevant data.

![38-Copia-5.png](https://i.postimg.cc/BnH92Ypx/38-Copia-5.png)

***

6. Você pode escolher se o campo vai ocupar um espaço de uma linha inteira ou apenas a metade.

![38-Copia-6.png](https://i.postimg.cc/Jh8wxNYS/38-Copia-6.png)

***

7. Você pode escolher se o campo vai ficar desabilitado para o usuário inserir qualquer valor, sendo assim ele só vai poder ver o que está dentro desse campo sem que seja possível alterar.

![38-Copia-7.png](https://i.postimg.cc/vB8JFQsz/38-Copia-7.png)

***

8. Você pode escolher se o preenchimento do campo vai ser obrigatório ou não.

![38-Copia-8.png](https://i.postimg.cc/1tWLyLRZ/38-Copia-8.png)

***

9. Quando esta opção está marcada o documento que for do tipo upload só irá abrir na pasta digital para a pessoa que possuir a permissão de abri-lo.

![38-Copia-9.png](https://i.postimg.cc/fyJ1yBkS/38-Copia-9.png)

***

10. Dentro desse campo deve ser inserido o código do campo que se encontra dentro de uma grid, assim ele contará quantas vezes esse
campo foi inserido dentro da grid.

![38-Copia-10.png](https://i.postimg.cc/XqmmCdyH/38-Copia-10.png)

***

11. Dentro desse campo deve ser inserido o código do campo que se encontra dentro de uma grid, assim ele irá somar os valores desse campo todas as vezes que o usuário inseriu dentro da grid.

![38-Copia-11.png](https://i.postimg.cc/mZ50Jf6Y/38-Copia-11.png)

***

12. É possível deixar uma descrição de ajuda do que deve ser informado dentro do campo, facilitando então o preenchimento de quem estiver executando o formulário.

![38-Copia-12.png](https://i.postimg.cc/qM69db99/38-Copia-12.png)

***

13. Esse campo é o local onde deve ser informado um código de um campo de um formulário externo para que seja mapeado e gravado
internamente, possibilitando então buscar as informações do formulário externo.

![38-Copia-13.png](https://i.postimg.cc/2S4M1qjG/38-Copia-13.png)

***

14. Esta opção é para publicar o documento na pasta digital caso o campo seja de upload.

![38-Copia-14.png](https://i.postimg.cc/TPfSgRp6/38-Copia-14.png)

***

15. Ao selecionar esta opção, qualquer valor que for inserido pelo usuário nesse campo irá receber o formato de hora, por exemplo, recebe 2.5 ele vai exibir 02:30.

![38-Copia-15.png](https://i.postimg.cc/bvg5RKt2/38-Copia-15.png)

***

16. Se o campo for de prompt, ele tem o campo para digitar o código e um texto do lado para mostrar a descrição. Se esse checkbox estiver marcado, o campo não vai aparecer, ou seja, o usuário tem que sempre apertar na lupa e procurar no prompt.<br/>
A utilidade dessa opção é esconder códigos sensíveis, como por exemplo, um CPF.

![38-Copia-16.png](https://i.postimg.cc/sX2NHwYH/38-Copia-16.png)

***

17. Todo documento que é feito upload é assinado digitalmente (um metadado no pdf), exceto quando esse checkbox está marcado.<br/>
Isto era útil quando o processo de correspondência era com um formulário dinâmico, mas depois que mudou, nunca mais precisamos do campo.

![38-Copia-17.png](https://i.postimg.cc/G2SSWGzL/38-Copia-17.png)

***

18. Selecione um modelo de documento para quando o campo for do tipo upload apareça um link desse modelo definido para você baixar.

![38-Copia-18.png](https://i.postimg.cc/PJgVxHB0/38-Copia-18.png)

***

19. Confirmar e salvar propriedades do campo.

![38-Copia-19.png](https://i.postimg.cc/7P5xfNFN/38-Copia-19.png)

***

### EVENTOS

Na aba de eventos você pode adicionar uma determinada função que será executada após o usuário clicar no campo e sair dele, algumas funções e
variáveis se encontra ao lado direito da tela para facilitar no desenvolvimento de alguma função, é possível realizar outras funções dês de que seja escrita em Java script.

1. Dentro dessa tela é o local que você deve escrever a função Java script para
que ela então tenha funcionamento.
2. Variáveis: Nas variáveis se encontram o código dos campos presentes no formulário, esses códigos se encontram entre @@, elas são usadas dentro de funções em que sejam relacionadas a elas, por exemplo:<br/>
Supondo que você queira deixar o campo Nome invisível, para isso eu você deve ir nas funções javascript e procurar a função que permita deixar o campo invisível:<br/>
setInvisible(@NOME@);<br/>
A função acima fará com que o campo Nome fique invisível após o usuário passar pelo campo e sair dele, o campo ficará invisível porque a função está pegando à variável que se refere ao código do campo presente no formulário.
3. Funções javascript: As funções de javascript são um conjunto de instruções que executa uma tarefa ou calcula um valor, dentro dessa opção se encontra algumas funções que foram gravadas dentro do sistema para facilitar o usuário a realizar funções básicas dentro do sistema, como deixar um campo invisível, visível, habilitado, desabilitado, etc.
4. Funções de banco de dados: Dentro dessa opção se encontra algumas funções que foram incluídas dentro do sistema para facilitar o usuário a realizar a busca de algum valor que se encontra somente no banco de dados, um exemplo dessas funções seria:<br/>
consumeDB('BUSCARSERVIDORRH');<br/>
A função acima busca as informações do servidor conforme o seu cadastro na gestão de recursos humanos (RH).
5. Funções de WebService: Dentro dessa opção se encontra algumas funções que foram incluídas dentro do sistema para facilitar o usuário a realizar a busca de algum valor que se encontra em outros sistemas, um exemplo dessas funções seria:<br/>
consumeWS('CONSULTACEP');<br/>
A função acima busca os dados do endereço relacionado ao CEP que foi inserido dentro do campo.
6. Constantes: As constantes são valores fixos determinados no sistema para facilitar o usuário a obter a informação de algum valor usando uma função javascript, exemplo: <br/>
setValue(@NOME@,USERNAME);<br/>
A função acima está setando dentro do campo Nome o valor que se encontra na constante USERNAME, as constantes possui os dados da do usuário em
que executa o formulário.
7. Gerar Invisible: Quando clicado nesse botão será realizado uma função que faça todos os campos presentes no formulário ficarem invisíveis.
8. Gerar Disabled: Quando clicado nesse botão será realizado uma função que faça todos os campos presentes no formulário ficarem desabilitados para
edição, sendo assim ficará somente para leitura.
9. Confirmar e salvar propriedades do campo.

![39.png](https://i.postimg.cc/3xQKL87q/39.png)

Após criar o campo ele irá aparecer no formulário com um menu de opções ao lado do
campo, dentro desse menu se encontra as seguintes opções:

* Propriedades: Ao clicar nessa opção você será redirecionado para uma tela na qual permite realizar as alterações dos dados que você inseriu no momento em que criou campo.
* Script: Quando selecionado essa opção, será aberta a tela de eventos do campo.
* Acima: Move o campo para cima, trocando sua posição com o campo/grid que se encontra acima dele.
* Abaixo: Move o campo para baixo, trocando sua posição com o campo/grid que se encontra abaixo dele.
* Mover: Usada para definir em qual posição será movida o campo.
* Excluir o campo.

## ADICIONAR GRID NO FORMULÁRIO

Após você ter clicado no botão de adicionar grid na tela de formulários, será aberta
uma tela com os seguintes campos para você preencher:

1. Tabela: Esse campo você deve selecionar uma tabela em que a grid irá se
basear.
2. Nome da grid que está sendo criada.
3. Código da grid baseado no nome em que você definiu.
4. Obrigatório: Quando marcada essa opção significa que na hora da execução
do formulário a grid deve conter algum valor inserido dentro dela.
5. Confirmar e adicionar grid.

![40.png](https://i.postimg.cc/90vWHV9r/40.png)

Após criar a grid ela irá aparecer no formulário com um botão permitindo
adicionar campo e um menu ao lado direito com algumas opções:

1. Adicionar campo: Para saber como adicionar um campo clique aqui.
2. Propriedades: Para saber como alterar as propriedades da grid clique aqui.
* Acima: Move a grid para cima, trocando sua posição com o campo/grid que se
encontra acima dela.
* Abaixo: Move a grid para baixo, trocando sua posição com o campo/grid que
se encontra abaixo dela.
* Mover: Usada para definir em qual posição será movida a grid.
* Excluir a grid.

![41.png](https://i.postimg.cc/ncDFYj87/41.png)

## PROPRIEDADES DA GRID

Nas propriedades é possível alterar o Nome e o Código que você definiu na grid
quando estava criando ela, a opção de obrigatório permite você decidir se deverá ser
inserido obrigatoriamente algum valor dentro da grid ou não.

![42.png](https://i.postimg.cc/zDMDgwQ8/42.png)

## PROPRIEDADES DO FORMULÁRIO

Na tela de propriedades você pode adicionar uma determinada função que será
executada no mesmo momento em que o formulário for executado, também é
possível criar uma determinada função para chamá-la nos eventos de um
determinado campo, algumas funções e variáveis se encontra ao lado direito da
tela para facilitar no desenvolvimento de alguma função, é possível realizar
outras funções dês de que seja escrita em Java script.

1. Dentro dessa tela é o local que você deve escrever a função Java script para
que ela então tenha funcionamento.
2. Variáveis: Nas variáveis se encontram o código dos campos presentes no
formulário, esses códigos se encontram entre @@, elas são usadas dentro de
funções em que sejam relacionadas a elas, por exemplo:
Supondo que você queira deixar o campo Nome invisível, para isso você deverá
ir nas funções javascript e procurar a função que permita deixar o campo
invisível:<br/>
setInvisible(@NOME@);<br/>
A função acima fará com que o campo Nome fique invisível após a execução do
formulário, sendo assim ele nem se quer irá aparecer na tela, o campo ficará
invisível porque a função está pegando à variável que se refere ao código do
campo presente no formulário.<br/>
3. Funções javascript: As funções de javascript são um conjunto de instruções
que executa uma tarefa ou calcula um valor, dentro dessa opção se encontra
algumas funções que foram gravadas dentro do sistema para facilitar o usuário
a realizar funções básicas dentro do sistema, como deixar um campo invisível,
visível, habilitado, desabilitado, etc.
4. Funções de banco de dados: Dentro dessa opção se encontra algumas
funções que foram incluídas dentro do sistema para facilitar o usuário a realizar
a busca de algum valor que se encontra somente no banco de dados, um
exemplo dessas funções seria:<br/>
consumeDB('BUSCARSERVIDORRH');<br/>
A função acima busca as informações do servidor conforme o seu cadastro na
gestão de recursos humanos (RH).<br/>
5. Funções de WebService: Dentro dessa opção se encontra algumas funções
que foram incluídas dentro do sistema para facilitar o usuário a realizar a busca
de algum valor que se encontra em outros sistemas, um exemplo dessas
funções seria:<br/>
consumeWS('CONSULTACEP');<br/>
A função acima busca os dados do endereço relacionado ao CEP que foi
inserido dentro do campo.<br/>
6. Constantes: As constantes são valores fixos determinados no sistema para
facilitar o usuário a obter a informação de algum valor usando uma função
javascript, exemplo:<br/>
setValue(@NOME@,USERNAME);<br/>
A função acima está setando dentro do campo Nome o valor que se encontra
na constante USERNAME, as constantes possui os dados da do usuário em
que executa o formulário.<br/>
7. Gerar Invisible: Quando clicado nesse botão será realizado uma função que
faça todos os campos presentes no formulário ficarem invisíveis.
8. Gerar Disabled: Quando clicado nesse botão será realizado uma função que
faça todos os campos presentes no formulário ficarem desabilitados para
edição, sendo assim ficará somente para leitura.
9. Outras funções: Dentro dessa aba é possível criar funções para que possam
ser chamadas dentro dos eventos de um determinado campo.

![43.png](https://i.postimg.cc/FK9h4TYg/43.png)