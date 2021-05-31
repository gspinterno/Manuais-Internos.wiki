## Metadatas de atividades (Formulário dinâmico)
### Metadatas iniciais
1. Código formulário-Metadata do tipo prompt que é usado para inserir o código de um formulário no qual será preenchido assim que o usuário executar a atividade.
 

### Estatísticas

1. Tipo de entidade responsável pela execução da atividade – Usado para definir qual tipo de entidade será responsável pela execução da atividade, seja cidadão, servidor público, sistema ou fornecedor.
 

### Conclusão

1. Mensagem para exibição na conclusão da atividade – Neste campo é possível configurar uma mensagem que será exibida ao usuário quando a atividade for completada em substituição a mensagem padrão (‘Você está prestes a concluir esta atividade. Deseja continuar?’).
 

### Anexos

1. Aguardar publicação de anexos? –Quando esse metadata for marcado como “Sim” os documentos que forem anexados pelo usuário só serão publicados pela atividade de script “Publicar anexos” na qual deve ser usado em concomitância da configuração de Relevant Data para gravar os Ids dos documentos anexados.

 

2. Relevant data para gravar Ids dos anexos – Esse metadata é usado para gravar os Ids dos anexos, permitindo então publicá-los quando for necessário, esse Relevant data deve ser usado em uma atividade de script “Publicar anexos” e em concomitância com a configuração ‘Aguardar publicação de anexos’.

 









### Outros

1.	Marcar com sim, caso esta atividade seja a primeira do fluxo–Esse metadata deve ser marcado como “Sim” para que os seguintes metadatas tenham efeito:
"Aguardar publicação de anexos?";
"Relevant data para gravar Ids dos anexos";
"Carimbar documento(s) PDF?";

 

2. Auto-executar? –Esta propriedade é utilizada quando se deseja que esta atividade em questão seja auto executada após uma atividade anterior ser concluída. Utiliza-se apenas quando há uma sequencia de atividades que uma mesma pessoa precisa executar evitando que após a conclusão de uma atividade o usuário precise ir ai inbox e executar outra tarefa na sequência do mesmo processo.
 
 
## Metadatas de atividades (Despachar)
### Opção 1 

1. Descrição da opção 1 – Local onde é descrito o nome do campo combo-box que será mostrado na tela.
 
2.Lista de opções 1 – Nessa lista você pode incluir um ou mais valores que serão mostrados dentro do combo-box para que o usuário selecione uma dessas opções inclusas.
 
 

Na tela de despacho o combo será mostrado conforme a imagem abaixo:
 

3. Gravar opção 1 em Relevant Data–Esse metadata permite selecionar qual será o relevant data ele que vai armazenar o valor selecionado na lista de opções, esse valor é passado pela função presente dentro do Gateway para verificar qual caminho o fluxo deve seguir.
 
4. Gravar descrição da opção 1 em Relevant Data– Esse Metadata permite indicar um relevant data que armazenará a descrição da opção selecionada no combo box. Por exe: Se for selecionado a opção 1, neste relevant será gravado “Aceita solicitação e emite taxa”. 
 
### Opção 2 / Opção 3 / Opção 4
1. Descrição da Opção –Mesmo procedimento da Opção 1.
2. Lista de opções –Mesmo procedimento da Opção 1.
3. Gravar opção em Relevant Data - Mesmo procedimento da Opção 1.
4. Gravar descrição da opção em Relevant Data–Mesmo procedimento da Opção 1.
5. Configurar habilitação da opção–Essa configuração permite definir quando a opção 2, 3 ou 4 será habilitada. 
- Para manter o campo visível na tela sem nenhuma condição você deve selecionar a opção “Desabilitado”;
- Caso você selecionar a opção “Habilitar quando opção...1/2/3” ou “Habilitado”, você deverá informar um valor válido para habilitar a opção.
 
6. Valores válidos para habilitar opção - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação do combo de usuário, esse valor pode ser o código presente na lista de opções.

 
 

### Combo usuário
1. Filtro de papel para combo de usuários–Dentro desse filtro você deve escolher quais são as roles (papéis) que o usuário deve possuir para que seja possível escolhe-lo dentro desse combo.
 
2. Filtro de UOs da instancia para o combo de usuário–Este campo habilita para que apenas usuários que estão na Unidade Organizacional que se encontra o processo sejam listados, evitando que apareçam pessoas com roles especificas de outras unidades organizacionais. 
 

3. Configurar habilitação do combo de usuário– Configura qual campo de opção será usado para teste de visibilidade do campo de usuário, por exemplo, se for selecionado “Habilitar quando opção 1”, isto significa que o combo de usuário só será exibido quando o campo de “Opção 1” for selecionado um valor válido configurado nos valores validos para habilitação. 
Caso queira habilitar o combo de usuário para todas as “Opções” você deve selecionar “Habilitado”.
 

4. Valores validos para habilitação do combo de usuário – Dentro desse metadata você deve incluir quais são os valores válidos para habilitação do combo de usuário, esse valor deverá ser o código presente na lista de opções ou se caso o combo for “Habilitado” deve ser informado qualquer valor nesse campo para que o combo fique a mostra na tela.
 

5. Gravar usuário selecionado no combo em Relevant Data – Esta opção permite selecionar em qual relevant data será armazenado o usuário que foi selecionado no combo.
 
6. Combo usuário obrigatório? – Este metadata permite você obrigar o usuário a selecionar um usuário.
 
7. Exibir apenas usuários do local selecionado? : Quando esta configuração esta habilitada o sistema ira filtrar os usuários contidos no local selecionado, campo este que deverá ser habilitado para o usuário selecionar antes do campo de usuário. 
 

8. Gravar usuário atual no Relevant Data: Armazena usuário que executou a atividade em Relevant Data informado.
 
9. Exibir opção de lista de usuários – Quando selecionado a opção “Sim” uma lista será mostrada na tela permitindo adicionar um ou mais usuários.
 

Será mostrada na tela para o usuário a opção de “Adicionar usuário”.
 
Uma nova tela será aberta conforme a imagem abaixo, nela será possível buscar e selecionar quais os usuários serão selecionados.
 

1. Gravar usuários da lista em Relevant Data - Esta opção permite selecionar em qual relevant data será armazenado os usuários que foram selecionados na lista.
 



2. Exibir combo de usuário via prompt – Quando essa opção for marcada como “Sim” será mostrado na tela uma opção de “Pesquisar usuário” que quando for selecionada automaticamente será aberta uma nova tela permitindo pesquisar e selecionar o usuário desejado.
 
 
 
### Taxas da atividade
1. Descrição da taxa– Nesse metadata deve ser informado qual será a descrição da taxa.
 
2. Configurar habilitação do campo taxa - Essa configuração permite definir quando a opção 2, 3 ou 4 será habilitada. 
- Para manter o campo visível na tela sem nenhuma condição você deve selecionar a opção “Desabilitado”;
- Caso você selecionar a opção “Habilitar quando opção... 1/2/3” ou “Habilitado”, você deverá informar um valor válido para habilitar a opção. 
 
3. Valores válidos para habilitar Taxa - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação de taxa, esse valor pode ser o código presente na lista de opções.
 
4. Roles habilitadas para emissão da taxa–Aqui são configuradas as roles que poderão emitir taxa, fazendo com que um usuário sem a permissão de emitir taxa, não possa selecionar uma opção do combo de qualquer uma das opções (1, 2, 3 ou 4) e tampouco possam visualizar campo para selecionar taxas, até por que a opção de visibilidade não será disponibilizado para o usuário em questão.
 
5. Relevant data para armazenar taxa selecionada – Neste metadata é possível selecionar qual será o relevant data que irá armazenar a taxa selecionada.
 
6. Relevant data para armazenar fator taxa informado- Neste metadata é possível selecionar qual será o relevant data que irá armazenar o fator taxa informado.

 
7. Relevant data para armazenar valor taxa calculado – Neste metadata é possível selecionar qual será o relevant data que irá armazenar o calculado da taxa.


8. Valor da taxa informado pelo usuário: Habilita o usuário a informar por livre arbítrio o valor da taxa a ser emitida. 


### Órgão
1. Configurar opção de habilitação de órgão - Essa configuração permite definir quando a opção 2, 3 ou 4 será habilitada. 
- Para manter o campo visível na tela sem nenhuma condição você deve selecionar a opção “Desabilitado”;
- Caso você selecionar a opção “Habilitar quando opção... 1/2/3” ou “Habilitado”, você deverá informar um valor válido para habilitar a opção. 

 

2. Valores validos para habilitação do combo de Órgão - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação do combo de órgão, esse valor pode ser o código presente na lista de opções.
	 
Após configurar a habilitação do combo órgão, ele será mostrado na tela conforme a imagem abaixo:

	 

### Local
1. Configurar opção de habilitação de local - Essa configuração permite definir quando a opção 2, 3 ou 4 será habilitada. 
- Para manter o campo visível na tela sem nenhuma condição você deve selecionar a opção “Desabilitado”;
- Caso você selecionar a opção “Habilitar quando opção... 1/2/3” ou “Habilitado”, você deverá informar um valor válido para habilitar a opção. 

 

3. Valores validos para habilitação do combo de Local - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação de local, esse valor pode ser o código presente na lista de opções.
 

Após configurar a habilitação do campo local, ele será mostrado na tela conforme a imagem abaixo:
 


### Documentos Requisito
1. Códigos de modelos de requisito de documento: Aqui é possível informar documentos que serão solicitados obrigatoriamente na atividade, podendo inclusive se assim estiver configurado no modelo, disponibilização do modelo para download no campo de requisito de documento na atividade despachar.
 
### Execução da Tarefa
1. Gravar usuário em Relevant Data – Este campo permite selecionar qual relevant data irá armazenar o usuário que executou a tarefa.

2. Gravar data de criação em Relevant Data - Este campo permite selecionar qual relevant data irá armazenar a data de quando a atividade foi criada pelo usuário.


3. Gravar data de finalização em Relevant Data - Este campo permite selecionar qual relevant data irá armazenar a data de quando a atividade foi finalizada pelo usuário.

4. Gravar mensagem do despacho em Relevant Data – Essa opção permite selecionar um Relevant data que irá armazenar qual foi a mensagem deixada no despacho pelo usuário que executou a atividade.


5. Correspondência sendo lida: Esta configuração deve ser selecionada quando se tratar de uma atividade de correspondência e apenas lá.

6. Auto-executar? –Esta propriedade é utilizada quando se deseja que esta atividade em questão seja auto executada após uma atividade anterior ser concluída. Utiliza-se apenas quando há uma sequencia de atividades que uma mesma pessoa precisa executar evitando que após a conclusão de uma atividade o usuário precise ir ai inbox e executar outra tarefa na sequência do mesmo processo.

### Encaminhamento

1. Tipo encaminhamento: Campo para configurar opções similar ao campo de seleção 1, 2, 3 e 4, porém é uma configuração que não esta mais sendo utilizada (deprecated).

### Segurança

1. Roles liberadas para segurança de documentos

### Estatísticas

1. Tipo de entidade responsável pela execução da atividade – Mesmo funcionamento dos metadatas do Formulário dinâmico.

### Conclusão

1. Mensagem para exibição na conclusão da atividade – Mesmo funcionamento dos metadatas do Formulário dinâmico.

### Anexos

1. Aguardar publicação de anexos? – Mesmo funcionamento dos metadatas do Formulário dinâmico.
2. Relevant data para gravar Ids dos anexos – Mesmo funcionamento dos metadatas do Formulário dinâmico.
