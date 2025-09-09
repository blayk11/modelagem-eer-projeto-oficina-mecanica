# Sistema de Gerenciamento de Oficina Mecânica

Este projeto tem como objetivo modelar e implementar um banco de dados relacional para o controle e execução de ordens de serviço em uma oficina mecânica. A modelagem foi feita com base em uma narrativa funcional que contempla clientes, veículos, equipes de mecânicos, serviços, peças e o fluxo completo de autorização e execução.

---

## Objetivo

Desenvolver um esquema conceitual e lógico que permita:

- Registrar ordens de serviço (OS) com data, status e valor total
- Associar veículos a clientes e ordens de serviço
- Vincular equipes e mecânicos aos serviços executados
- Controlar peças utilizadas e mão de obra aplicada
- Rastrear autorização do cliente e progresso da execução

---

## Estrutura do Banco de Dados

### 🔹 Entidades principais

- **Cliente**: `idCliente`, `nome`, `celular`, `email`, `endereco`
- **Veiculo**: `idVeiculo`, `idCliente`, `placa`, `modelo`, `ano`
- **Mecanico**: `idMecanico`, `idEquipe`, `nome`, `endereco`, `especialidade`
- **Equipe**: `idEquipe`, `nomeEquipe`
- **Servico**: `idServico`, `idEquipe`, `descricao`, `prazoEstimado_dias`, `autorizado`
- **Peca**: `idPeca`, `descricao`, `valorUnitario`

### 🔸 Entidades associativas e operacionais

- **Ordem_de_Servico**:  
  `idOS`, `idCliente`, `idVeiculo`, `idEquipe`, `dataEmissao`, `dataConclusao`, `valorTotal`, `status`

- **OS_Mao_de_Obra**:  
  `idServico`, `descricaoServico`, `valorMaodeobra`

- **OS_Peca**:  
  `idPeca`, `descricaoPeca`, `valorPeca`

- **Usada_Usou** (peças utilizadas):  
  `idServico`, `idPeca`, `quantidade`

- **ExecucaoServico**:  
  `idExecucaoServico`, `idServico`, `idEquipe`, `dataInicio`, `dataFim`, `statusExecucao`

---

## Fluxo de Funcionamento

1. **Cliente leva veículo à oficina**
2. **Atendente de mecânicos avalia e preenche OS**
3. **OS é atribuída a uma equipe**
4. **Equipe avalia os serviço e consulta o custo de mão de obra e peças por serviçoem tabela no sistema**
5. **Peças são aplicadas e registradas com quantidade**
6. **Valor total da OS é calculado**
7. **Cliente autoriza execução (`autorizado = TRUE`)**
8. **Execução é registrada com datas e status**
9. **Os serviços aprovados são concluídos**
10. **Status da OS é atualizado para `concluída`**

---

## Testes e Validação

- Inserções simuladas para clientes, veículos, serviços e peças
- Consultas para rastrear histórico por cliente e veículo
- Views para cálculo automático de valor total da OS
- Triggers para atualização de status com base na execução
###### (ainda não executados) 

---

## Tecnologias Utilizadas

- **MySQL Workbench** para modelagem EER
- **SQL** para criação de tabelas, relacionamentos e consultas
- **Modelo EER** com cardinalidade e integridade referencial

---

## Observações

- O campo `autorizado` na OS permite controle de execução
- A entidade `ExecucaoServico` garante rastreabilidade do progresso
- A tabela `Usada_Usou` permite controle detalhado de peças aplicadas

