# TICKET MACHINE - INSPEÇÃO
# PROF. CALEBE DE PAULA BIANCHINI

## 1 Engenharia de Requisitos
As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação.

### 1.1 Catálogo dos Atores
<table>
<tr>    <th>Ator</th>    <th>Descrição</th>  </tr>
  <tr>    <td>Cliente</td>    <td>Usuário da máquina de vender bilhetes</td>  </tr>
</table>

### 1.2 Diagrama dos Casos de Uso
![](http://i.imgur.com/byxpDRy.png)
### 1.3 Especificação dos Casos de Uso
### 1.3.1 CSU01 – Inserir dinheiro
<table>
<tr> <th>Identificador</th> <td>CSU01</td></tr>
 <tr> <th>Nome</th> <td>Inserir dinheiro</td> </tr>
<tr>  <th>Atores</th>  <td>Cliente</td>  </tr>
<tr>    <th>Sumário </th>    
<td>Uma quantia de dinheiro é inserida na máquina. É importante
ressaltar que essa quantia sempre é representada por uma única
nota de papel-moeda</td>  </tr>
<tr>    <th>Complexidade </th>    <td>Médio</td>  </tr>
<tr>    <th>Regras de Negócio</th>    <td>N/D</td>  </tr>
<tr>    <th>Pré-condições</th>    <td>N/D</td>  </tr>
<tr>    <th>Pós-condição</th>    <td>Inserir dinheiro</td>  </tr>
<tr>    <th>Pontos de Inclusão</th>    <td>N/D</td>  </tr>
<tr>    <th>Pontos de Extensão</th>    <td>N/D</td>  </tr>
</table>

<table>
<tr><th colspan="2"> Fluxo Principal </th></tr>
<tr> <th>Ações do Ator </th> <th>Ações do Sistema</th></tr>
<tr> <td> 1. O Cliente insere uma nota de papelmoeda. </td> <td> </td> </tr>
<tr> <td> </td> <td> 2. O Sistema mostra uma mensagem
informando para o Cliente aguardar
alguns instantes.</td></tr>
<tr> <td> </td> <td> 3. O Sistema valida a nota de papel-moeda
inserida.</td></tr>
<tr> <td> </td> <td> 4. O Sistema adiciona o valor ao saldo
disponível.</td></tr>
<tr> <td> </td> <td> 5. O Sistema informa que a nota de papelmoeda
foi aceita.</td></tr>
<tr> <td> </td> <td> 6. O sistema informa o saldo atual. Caso
de Uso é encerrado.</td></tr>
</table>

<table>
<tr><th colspan="2"> Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda. </th></tr>
<tr> <th>Ações do Ator </th> <th>Ações do Sistema</th></tr>
<tr> <td>  </td> <td>1. O Sistema devolve a nota de papelmoeda </td> </tr>
<tr> <td> </td> <td> 2. Enquanto o Cliente não retirar a nota de
papel-moeda, o Sistema informa que a
nota de papel-moeda é inválida.
</td></tr>
<tr> <td> 3. O Cliente retira a nota de papel-moeda.</td> <td> </td></tr>
<tr> <td> </td> <td> 4. Volta ao passo 6 do Fluxo Principal.</td></tr>
</table>

### 1.3.2 CSU02 – Solicitar bilhete

<table>
<tr> <th>Identificador</th> <td>CSU02</td></tr>
 <tr> <th>Nome</th> <td>Solicitar bilhete</td> </tr>
<tr>  <th>Atores</th>  <td>Cliente</td>  </tr>
<tr>    <th>Sumário </th>    
<td>Um único bilhete de transporte é impresso.</td>  </tr>
<tr>    <th>Complexidade </th>    <td>Fácil</td>  </tr>
<tr>    <th>Regras de Negócio</th>    <td>N/D</td>  </tr>
<tr>    <th>Pré-condições</th>    <td>N/D</td>  </tr>
<tr>    <th>Pós-condição</th>    <td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td>  </tr>
<tr>    <th>Pontos de Inclusão</th>    <td>N/D</td>  </tr>
<tr>    <th>Pontos de Extensão</th>    <td>N/D</td>  </tr>
</table>

<table>
<tr><th colspan="2"> Fluxo Principal </th></tr>
<tr> <th>Ações do Ator </th> <th>Ações do Sistema</th></tr>
<tr> <td> 1. O Cliente solicita impressão do bilhete
de transporte </td> <td> </td> </tr>
<tr> <td> </td> <td> 2. O Sistema verifica o saldo e emite o
bilhete.</td></tr>
<tr> <td> 3. O sistema informa o saldo atual. Caso
de Uso é encerrado.</td> <td> </td></tr>
</table>

<table>
<tr><th colspan="2"> Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete. </th></tr>
<tr> <th>Ações do Ator </th> <th>Ações do Sistema</th></tr>
<tr> <td>  </td> <td>1. O Sistema informa que o saldo é
insuficiente </td> </tr>
<tr> <td> </td> <td> 2. Volta ao passo 3 do Fluxo Principal.</td></tr>
</table>

### 1.3.2 CSU03 – Solicitar troco

<table>
<tr> <th>Identificador</th> <td>CSU03</td></tr>
 <tr> <th>Nome</th> <td>Solicitar troco</td> </tr>
<tr>  <th>Atores</th>  <td>Cliente</td>  </tr>
<tr>    <th>Sumário </th>    
<td>O troco é devolvido. Vale ressaltar que o troco também é em
nota de papel-moeda.</td>  </tr>
<tr>    <th>Complexidade </th>    <td>Fácil</td>  </tr>
<tr>    <th>Regras de Negócio</th>    <td>N/D</td>  </tr>
<tr>    <th>Pré-condições</th>    <td>N/D</td>  </tr>
<tr>    <th>Pós-condição</th>    <td>O valor em nota de papel-moeda é devolvido e o saldo
disponível é zerado</td>  </tr>
<tr>    <th>Pontos de Inclusão</th>    <td>N/D</td>  </tr>
<tr>    <th>Pontos de Extensão</th>    <td>N/D</td>  </tr>
</table>

<table>
<tr><th colspan="2"> Fluxo Principal </th></tr>
<tr> <th>Ações do Ator </th> <th>Ações do Sistema</th></tr>
<tr> <td> 1. O Cliente solicita devolução do saldo
restante como troco.</td> <td> </td> </tr>
<tr> <td> </td> <td> 2. O Sistema verifica o saldo e devolve a
quantidade do saldo em notas de papelmoeda.</td></tr>
<tr> <td></td> <td>3. O Sistema zera o valor do saldo. </td></tr>
<tr> <td></td> <td>3. O sistema informa o saldo atual. Caso
de Uso é encerrado. </td></tr>
</table>

### 1.4 Protótipos
### 1.4.1 Tela principal
![](http://i.imgur.com/Rv8LQSm.png)
## 2 Projeto Orientado a Objetos
### 2.1 Diagrama de Classes Principal
![](http://i.imgur.com/uL9Swwe.png)
### 2.2 Diagrama de Classes de interação
![](http://i.imgur.com/N3Z5QPq.png)
### 2.3 Diagrama de Seqüência – Inserir dinheiro
![](http://i.imgur.com/F0kur3N.png)
### 2.4 Diagrama de Seqüência – Solicitar bilhete
![](http://i.imgur.com/0kmewQh.png)
### 2.5 Diagrama de Seqüência – Solicitar troco
![](http://i.imgur.com/RNwgyQJ.png)


