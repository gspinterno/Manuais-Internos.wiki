## METADATAS DE ATIVIDADES (TELA DE FORMULÁRIO DINÂMICO)

***

* Código formulário - Ao você selecionar o prompt de pesquisa nesse campo será aberto uma lista com todos os formulários que foram criados, você pode selecionar um deles para que o usuário preencha na execução da atividade do processo.

![Metadas-Iniciais-Cod-Form.png](https://i.postimg.cc/R0s6MQ9x/Metadas-Iniciais-Cod-Form.png)


* Instância


* Parâmetro extra


* Multi instância?


* Lista de usuários que executaram


***

### ESTATÍSTICAS

* Tipo de entidade responsável pela execução da atividade – Usado para definir qual tipo de entidade será responsável pela execução da atividade do processo, seja cidadão, servidor público, sistema ou fornecedor.<br/>
Exemplo, para que a atividade seja executada somente por um usuário cidadão, você deve selecionar a opção "Cidadão". O mesmo deve ser realizado caso você queira que a entidade responsável seja um servidor público, sistema ou fornecedor.

![Estatistica-Tipo-Entidade-Execucao.png](https://i.postimg.cc/wB7JRbwj/Estatistica-Tipo-Entidade-Execucao.png)

***

### CONCLUSÃO

* Mensagem para exibição na conclusão da atividade – Neste campo é possível configurar uma mensagem que será exibida ao usuário quando a atividade for completada em substituição a mensagem padrão (‘Você está prestes a concluir esta atividade. Deseja continuar?’).

![Conclusao-Mensagem.png](https://i.postimg.cc/SR2kWCw8/Conclusao-Mensagem.png)

***

### ANEXOS

Os metadatas **anexos** da tela de formulário dinâmico são usados somente para decidir e configurar quando deve ocorrer a publicação dos documentos que foram anexados na atividade em que o usuário executou.

1. Aguardar publicação de anexos? – Quando esse metadata for marcado como “Sim” os documentos que forem anexados pelo usuário só serão publicados pela atividade de script “Publicar anexos” na qual deve ser usado em concomitância da configuração de Relevant Data para gravar os Ids dos documentos anexados.

![Anexos-Aguardar-Publicacao.png](https://i.postimg.cc/hPMfbWZ1/Anexos-Aguardar-Publicacao.png)

2. Relevant data para gravar Ids dos anexos – Esse metadata é usado para gravar os Ids dos anexos, permitindo então publicá-los quando for necessário, esse Relevant data deve ser usado em uma atividade de script “Publicar anexos” e em concomitância com a configuração ‘Aguardar publicação de anexos’.

![Anexos-Relevant-Gravar-Ids-Anexos.png](https://i.postimg.cc/28C1Z8G5/Anexos-Relevant-Gravar-Ids-Anexos.png)

***

### OUTROS

1. Marcar com sim, caso esta atividade seja a primeira do fluxo – Quando esta atividade for a primeira do fluxo esse metadata deve ser marcado como “Sim” para que os seguintes metadatas tenham efeito:<br/>
"Aguardar publicação de anexos?";<br/>
"Relevant data para gravar Ids dos anexos";<br/>
"Carimbar documento(s) PDF?";<br/>

![Outros-Primeira-Atividade-Fluxo.png](https://i.postimg.cc/xjN4r9Vt/Outros-Primeira-Atividade-Fluxo.png)

2. Auto-executar? – Esta propriedade é utilizada quando se deseja que esta atividade em questão seja auto executada após uma atividade anterior ser concluída. Utiliza-se apenas quando há uma sequencia de atividades que uma mesma pessoa precisa executar evitando que após a conclusão de uma atividade o usuário precise ir ao inbox e executar outra tarefa na sequência do mesmo processo.

![Outros-Auto-Executar.png](https://i.postimg.cc/gk9Bm1Yd/Outros-Auto-Executar.png)

***
 
## METADATAS DE ATIVIDADES (TELA DE DESPACHO)

### OPÇÃO 1

Dentro dessa lista de **opção 1** é possível configurar um campo do tipo combo box na tela.

1. Descrição da opção 1 – Local onde é descrito o nome do campo combo-box que será mostrado na tela que será aberta na execução da atividade do processo.
 
![Opcao1-Descricao.png](https://i.postimg.cc/8ztPWR5K/Opcao1-Descricao.png)

2. Lista de opções 1 – Nessa lista você deve incluir um código e uma descrição para a opção a ser mostrada no combo, o código que você informar será armazenado no relevant data que você deve configurar no metadata 'Gravar opção 1 em Relevant Data'.
 
![Opcao1-Lista-Opcoes1.png](https://i.postimg.cc/PJsthK3x/Opcao1-Lista-Opcoes1.png)

![Opcao1-Lista-Opcoes2.png](https://i.postimg.cc/Fsv9BWkC/Opcao1-Lista-Opcoes2.png)

Na tela de despacho o combo será mostrado conforme a imagem abaixo:

![Opcao1-Lista-Opcoes3.png](https://i.postimg.cc/jqPxv02J/Opcao1-Lista-Opcoes3.png)

3. Gravar opção 1 em Relevant Data – Esse metadata permite selecionar qual será o relevant data ele que vai armazenar o valor selecionado na lista de opções, esse valor é passado pela função presente dentro do Gateway para verificar qual caminho o fluxo deve seguir.<br/>
Este relevant data configurado pode ser utilizado para realizar alternativas de rotas do fluxo, conforme a opção selecionada no combo o processo irá seguir determinado caminho conforme o valor retornado nesse relevant data, para realizar rotas alternativas no fluxo você deve acessar o fluxo no Genexus 16 Business Process Modeler.

![Opcao1-Gravar-Opcao-Em-Rel-Dat.png](https://i.postimg.cc/fL0w61vp/Opcao1-Gravar-Opcao-Em-Rel-Dat.png)

4. Gravar descrição da opção 1 em Relevant Data – Esse Metadata permite indicar um relevant data que armazenará a descrição da opção selecionada no combo box. Por exemplo: Se for selecionado a opção 1, neste relevant será gravado “Aceita solicitação e emite taxa”. 
 
![Opcao1-Gravar-Desc-Opcao-Em-Rel-Dat.png](https://i.postimg.cc/43y41YHJ/Opcao1-Gravar-Desc-Opcao-Em-Rel-Dat.png)

***

### OPÇÃO 2 / OPÇÃO 3 / OPÇÃO 4

Dentro das listas de **opções 2, 3 e 4** é possível configurar um campo do tipo combo box na tela conforme o campo de **opção 1**.

1. Descrição da Opção – Mesmo procedimento da Opção 1 explicado acima.
2. Lista de opções – Mesmo procedimento da Opção 1 explicado acima.
3. Gravar opção em Relevant Data - Mesmo procedimento da Opção 1 explicado acima.
4. Gravar descrição da opção em Relevant Data – Mesmo procedimento da Opção 1 explicado acima.
5. Configurar habilitação do combo – Configura qual combo será usado para teste de visibilidade do campo, por exemplo, se for selecionado “Habilitar quando opção 1”. Isto significa que o combo só será exibido quando o combo de “Opção 1” for selecionado um valor válido que foi configurado nos valores validos para habilitação.
 
![Opcao2-3-4-Config-Habilitacao.png](https://i.postimg.cc/1RjTjM7h/Opcao2-3-4-Config-Habilitacao.png)

6. Valores válidos para habilitar opção - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação do combo de usuário, esse valor pode ser o código presente na lista de opções.<br/>
Por exemplo, se nas configurações de habilitação do combo você selecionou a opção "Habilitar quando opção 1" significa que o valor válido para habilitação do combo deverá ser o código de alguma das opções presentes na lista do campo combo de opção 1.

![Opcao2-3-4-Valores-Val-Habilitar1.png](https://i.postimg.cc/x8h4NTNT/Opcao2-3-4-Valores-Val-Habilitar1.png)

![Opcao2-3-4-Valores-Val-Habilitar2.png](https://i.postimg.cc/BQPy9DR8/Opcao2-3-4-Valores-Val-Habilitar2.png)

***

### COMBO USUÁRIO

Dentro da lista de **combo usuário** é possível realizar a configuração de um campo de seleção de usuários para que ele apareça na tela de execução da atividade.

1. Filtro de papel para combo de usuários – Dentro desse filtro você deve escolher quais são as roles (papéis) que o usuário deve possuir para que seja possível escolhe-lo dentro desse combo.
 
![Comb-User-Filtro-Papel.png](https://i.postimg.cc/Qxgzdsxs/Comb-User-Filtro-Papel.png)

2. Filtro de UOs da instancia para o combo de usuário – Este campo habilita para que apenas usuários que estão na Unidade Organizacional que se encontra o processo sejam listados, evitando que apareçam pessoas com roles especificas de outras unidades organizacionais. 
 
![Comb-User-Filtro-UOs-Instancia.png](https://i.postimg.cc/W12HDKhZ/Comb-User-Filtro-UOs-Instancia.png)

3. Configurar habilitação do combo de usuário – Configura qual campo de opção será usado para teste de visibilidade do campo de usuário, por exemplo, se for selecionado “Habilitar quando opção 1”, isto significa que o combo de usuário só será exibido quando o campo de “Opção 1” for selecionado um valor válido que foi  configurado nos valores validos para habilitação. <br/>
Caso queira habilitar o combo de usuário para todas as “Opções” você deve selecionar “Habilitado”.
 
![Comb-User-Config-Habil.png](https://i.postimg.cc/DzwHNDhh/Comb-User-Config-Habil.png)

4. Valores válidos para habilitação do combo de usuário – Dentro desse metadata você deve incluir quais são os valores válidos para habilitação do combo de usuário, esse valor deverá ser o código presente na lista de opções ou se caso o combo for “Habilitado” deve ser informado qualquer valor nesse campo para que o combo fique a mostra na tela.<br/>
Por exemplo, se nas configurações de habilitação do combo você selecionou a opção "Habilitar quando opção 1" significa que o valor válido para habilitação do combo deverá ser o código de alguma das opções presentes na lista do campo combo de opção 1.
 
![Comb-User-Valor-Val.png](https://i.postimg.cc/QCG6jY2H/Comb-User-Valor-Val.png)

5. Gravar usuário selecionado no combo em Relevant Data – Esta opção permite selecionar em qual relevant data será armazenado o usuário que foi selecionado no combo.
 
![Comb-User-Grav-User-Selec-Combo.png](https://i.postimg.cc/FRJW5XnM/Comb-User-Grav-User-Selec-Combo.png)

6. Combo usuário obrigatório? – Este metadata é usado para que o campo seja preenchido de forma obrigatória na hora da execução da atividade do processo.
 
![Comb-User-Obrig.png](https://i.postimg.cc/Zn8wnFmj/Comb-User-Obrig.png)

7. Exibir apenas usuários do local selecionado? : Quando esta configuração esta habilitada o sistema ira filtrar os usuários contidos no local selecionado, campo este que deverá ser habilitado para o usuário selecionar antes do campo de usuário. 
 
![Comb-User-Exibir-User-Local-Selec1.png](https://i.postimg.cc/TwZsp3D2/Comb-User-Exibir-User-Local-Selec1.png)

8. Gravar usuário atual no Relevant Data: Armazena o usuário que executou a atividade em Relevant Data informado.
 
![Comb-User-Grav-User-Atual-Relev-Dat.png](https://i.postimg.cc/8ztnLH60/Comb-User-Grav-User-Atual-Relev-Dat.png)

9. Exibir opção de lista de usuários – Quando selecionado a opção “Sim” uma lista será mostrada na tela permitindo adicionar um ou mais usuários.
 
![Comb-User-Exibir-Opcao-Lista-User.png](https://i.postimg.cc/ZnpM3z88/Comb-User-Exibir-Opcao-Lista-User.png)

Será mostrada na tela para o usuário a opção de “Adicionar usuário”.
 
![Comb-User-Exibir-User-Local-Selec2.png](https://i.postimg.cc/Dy3DhmhB/Comb-User-Exibir-User-Local-Selec2.png)

Uma nova tela será aberta conforme a imagem abaixo, nela será possível buscar e selecionar quais os usuários serão selecionados.

![Comb-User-Exibir-User-Local-Selec3.png](https://i.postimg.cc/430LSxwv/Comb-User-Exibir-User-Local-Selec3.png)

1. Gravar usuários da lista em Relevant Data - Esta opção permite selecionar em qual relevant data será armazenado os usuários que foram selecionados na lista.
 
![Comb-User-Grav-User-Lista-Em-Relev-Dat.png](https://i.postimg.cc/pdrcCFQX/Comb-User-Grav-User-Lista-Em-Relev-Dat.png)

2. Exibir combo de usuário via prompt – Quando essa opção for marcada como “Sim” será mostrado na tela uma opção de “Pesquisar usuário” que quando for selecionada automaticamente será aberta uma nova tela permitindo pesquisar e selecionar o usuário desejado.
 
![Comb-User-Exibir-Combo-User-Prompt1.png](https://i.postimg.cc/tgvwG5Rx/Comb-User-Exibir-Combo-User-Prompt1.png)

![Comb-User-Exibir-Combo-User-Prompt2.png](https://i.postimg.cc/85F3p6sn/Comb-User-Exibir-Combo-User-Prompt2.png)

![Comb-User-Exibir-Combo-User-Prompt3.png](https://i.postimg.cc/ryrb7xBD/Comb-User-Exibir-Combo-User-Prompt3.png)
 
***

### TAXAS DA ATIVIDADE

Dentro da lista de **taxas da atividade** é possível realizar a configuração de um campo de taxas para que ele apareça na tela de execução da atividade.

1. Descrição da taxa – Nesse metadata deve ser informado qual será a descrição do campo de taxa que será mostrado na tela.
 
![Taxa-Descricao.png](https://i.postimg.cc/qBmsXvBj/Taxa-Descricao.png)

2. Configurar habilitação do campo de taxa – Configura qual campo será usado para teste de visibilidade do campo de taxa, por exemplo, se for selecionado “Habilitar quando opção 1”. Isto significa que o campo de taxa só será exibido quando o combo de “Opção 1” for selecionado um valor válido que foi  configurado nos valores validos para habilitação.<br/>

![Taxa-Config-Hab.png](https://i.postimg.cc/yxr0Vvpw/Taxa-Config-Hab.png)

3. Valores válidos para habilitar Taxa - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação de taxa, esse valor pode ser o código presente na lista de opções.<br/>
Por exemplo, se nas configurações de habilitação do combo você selecionou a opção "Habilitar quando opção 1" significa que o valor válido para habilitação do combo deverá ser o código de alguma das opções presentes na lista do campo combo de opção 1. 


![Taxa-Valores-Val-Hab.png](https://i.postimg.cc/tTq6WLLK/Taxa-Valores-Val-Hab.png)

4. Roles habilitadas para emissão da taxa–Aqui são configuradas as roles que poderão emitir taxa, fazendo com que um usuário sem a permissão de emitir taxa, não possa selecionar uma opção do combo de qualquer uma das opções (1, 2, 3 ou 4) e tampouco possam visualizar campo para selecionar taxas, até por que a opção de visibilidade não será disponibilizado para o usuário em questão.
 
![Taxa-Roles-Hab-Emissao.png](https://i.postimg.cc/YSwYq48q/Taxa-Roles-Hab-Emissao.png)

5. Relevant data para armazenar taxa selecionada – Neste metadata é possível selecionar qual será o relevant data que irá armazenar a taxa selecionada.
 
![Taxa-Rel-Dat-Armazenar-Selec.png](https://i.postimg.cc/9FKyKg79/Taxa-Rel-Dat-Armazenar-Selec.png)

6. Relevant data para armazenar fator taxa informado- Neste metadata é possível selecionar qual será o relevant data que irá armazenar o fator taxa informado.

![Taxa-Rel-Dat-Armazenar-Fator-Inform.png](https://i.postimg.cc/zXVndYV5/Taxa-Rel-Dat-Armazenar-Fator-Inform.png)

7. Relevant data para armazenar valor taxa calculado – Neste metadata é possível selecionar qual será o relevant data que irá armazenar o calculado da taxa.

![Taxa-Rel-Dat-Armaz-Val-Calc.png](https://i.postimg.cc/Qd7c3gQy/Taxa-Rel-Dat-Armaz-Val-Calc.png)

8. Valor da taxa informado pelo usuário: Habilita o usuário a informar por livre arbítrio o valor da taxa a ser emitida. 

![Taxa-Val-Taxa-Informado-Pelo-User.png](https://i.postimg.cc/bvHbGzF0/Taxa-Val-Taxa-Informado-Pelo-User.png)

***

### ÓRGÃO

Dentro da lista de **órgão** é possível realizar a configuração de um campo do tipo combo box para que ele apareça na tela de execução da atividade, este campo é usado para selecionar um órgão, como por exemplo secretarias.

1. Configura qual combo será usado para teste de visibilidade do campo, por exemplo, se for selecionado “Habilitar quando opção 1”. Isto significa que o campo só será exibido quando o combo de “Opção 1” for selecionado um valor válido que foi  configurado nos valores validos para habilitação.

![Orgao-Config-Opcao-Hab.png](https://i.postimg.cc/sf4kPXXB/Orgao-Config-Opcao-Hab.png)

2. Valores validos para habilitação do combo de Órgão - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação do combo de órgão, esse valor pode ser o código presente na lista de opções.<br/>
Por exemplo, se nas configurações de habilitação do combo você selecionou a opção "Habilitar quando opção 1" significa que o valor válido para habilitação do combo deverá ser o código de alguma das opções presentes na lista do campo combo de opção 1.

![Orgao-Valor-Val-Hab.png](https://i.postimg.cc/025LVsMV/Orgao-Valor-Val-Hab.png)
	 
Após configurar a habilitação do combo órgão, ele será mostrado na tela conforme a imagem abaixo:

![Orgao-Combo-Tela.png](https://i.postimg.cc/BQhRyV24/Orgao-Combo-Tela.png)

***

### LOCAL

Dentro da lista de **local** é possível realizar a configuração de um campo do tipo prompt para que ele apareça na tela de execução da atividade, este campo é usado para pesquisar um local, como por exemplo a Praça do Cidadão.

1. Configura qual combo será usado para teste de visibilidade do campo, por exemplo, se for selecionado “Habilitar quando opção 1”. Isto significa que o campo só será exibido quando o combo de “Opção 1” for selecionado um valor válido que foi  configurado nos valores validos para habilitação.
 
![Local-Config-Opcao-Hab.png](https://i.postimg.cc/BZjhbnF9/Local-Config-Opcao-Hab.png)

2. Valores validos para habilitação do combo de Local - Dentro desse metadata você deve incluir quais são os valores válidos para habilitação de local, esse valor pode ser o código presente na lista de opções.<br/>
Por exemplo, se nas configurações de habilitação do combo você selecionou a opção "Habilitar quando opção 1" significa que o valor válido para habilitação do combo deverá ser o código de alguma das opções presentes na lista do campo combo de opção 1.

![Local-Valor-Val-Hab.png](https://i.postimg.cc/NGZdHv8y/Local-Valor-Val-Hab.png)

Após configurar a habilitação do campo local, ele será mostrado na tela conforme a imagem abaixo:
 
![Local-Campo-Tela.png](https://i.postimg.cc/z3mHXjgB/Local-Campo-Tela.png)

***

### DOCUMENTOS REQUISITO

Este metadata é usado para incluir documentos que serão solicitados na atividade.

* Códigos de modelos de requisito de documento: Aqui é possível informar documentos que serão solicitados obrigatoriamente na atividade, podendo inclusive se assim estiver configurado no modelo, disponibilização do modelo para download no campo de requisito de documento na atividade despachar.
 
![Doc-Cod-De-Modelo-De-Requisito.png](https://i.postimg.cc/KzknG4H0/Doc-Cod-De-Modelo-De-Requisito.png)

***

### EXECUÇÃO DA TAREFA

Na lista de **execução da tarefa** é possível gravar algumas informações da execução da tarefa, como por exemplo o usuário, datas, mensagem do campo de despacho, etc.

1. Gravar usuário em Relevant Data – Este campo permite selecionar qual relevant data irá armazenar o usuário que executou a tarefa.

![Exec-Gravar-User-Rel-Dat.png](https://i.postimg.cc/mrh9jtBT/Exec-Gravar-User-Rel-Dat.png)

2. Gravar data de criação em Relevant Data - Este campo permite selecionar qual relevant data irá armazenar a data de quando a atividade foi criada pelo usuário.

![Exec-Gravar-Data-Criacao-Rel-Dat.png](https://i.postimg.cc/m2N72vmW/Exec-Gravar-Data-Criacao-Rel-Dat.png)

3. Gravar data de finalização em Relevant Data - Este campo permite selecionar qual relevant data irá armazenar a data de quando a atividade foi finalizada pelo usuário.

![Exec-Gravar-Data-Finalizacao-Rel-Dat.png](https://i.postimg.cc/cLxwKFzg/Exec-Gravar-Data-Finalizacao-Rel-Dat.png)

4. Gravar mensagem do despacho em Relevant Data – Essa opção permite selecionar um Relevant data que irá armazenar qual foi a mensagem deixada no despacho pelo usuário que executou a atividade.

![Exec-Gravar-Mensagem-Do-Despacho-Rel-Dat.png](https://i.postimg.cc/VkKMXjy7/Exec-Gravar-Mensagem-Do-Despacho-Rel-Dat.png)

5. Correspondência sendo lida: Esta configuração deve ser selecionada quando se tratar de uma atividade de correspondência e apenas lá.

![Exec-Correspondencia-Sendo-Lida.png](https://i.postimg.cc/7Yyg4HMN/Exec-Correspondencia-Sendo-Lida.png)

6. Auto-executar? –Esta propriedade é utilizada quando se deseja que esta atividade em questão seja auto executada após uma atividade anterior ser concluída. Utiliza-se apenas quando há uma sequencia de atividades que uma mesma pessoa precisa executar evitando que após a conclusão de uma atividade o usuário precise ir ai inbox e executar outra tarefa na sequência do mesmo processo.

![Exec-Auto-Executar.png](https://i.postimg.cc/HWMQFc5x/Exec-Auto-Executar.png)

***

### ENCAMINHAMENTO

* Tipo encaminhamento: Campo para configurar opções similar ao campo de seleção 1, 2, 3 e 4, porém é uma configuração que não esta mais sendo utilizada (deprecated).

***

### ESTATÍSTICAS

* Tipo de entidade responsável pela execução da atividade – Mesmo funcionamento dos metadatas do Formulário dinâmico.

***

### CONCLUSÃO

* Mensagem para exibição na conclusão da atividade – Mesmo funcionamento dos metadatas do Formulário dinâmico.

***

### ANEXOS

1. Aguardar publicação de anexos? – Mesmo funcionamento dos metadatas do Formulário dinâmico.

2. Relevant data para gravar Ids dos anexos – Mesmo funcionamento dos metadatas do Formulário dinâmico.
