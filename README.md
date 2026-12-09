# Modelagem UML — B&J Distribuidora

Repositório dedicado à modelagem comportamental e de processos do sistema **B&J Distribuidora** (gestão de estoque, orçamentos, vendas, entregas e controle de acesso), implementado sob a abordagem **Diagrams as Code** utilizando **PlantUML** e automação de build via **GitHub Actions**.

## Arquitetura e Estrutura de Diretórios

O projeto adota uma estrutura modular separando o código-fonte dos diagramas (`diagramas/`), os estilos compartilhados (`_estilos.puml`) e os artefatos visuais gerados automaticamente (`assets/`):

```text
analise_projetos/
├── .github/
│   └── workflows/
│       └── gerar-diagramas.yml
├── assets/
│   ├── atividades/
│   │   ├── cadastro.png
│   │   ├── entregas.png
│   │   ├── estoque.png
│   │   ├── estoque-sub.png
│   │   └── vendas.png
│   ├── estados/
│   │   ├── orcamento.png
│   │   ├── pedido.png
│   │   └── reserva.png
│   ├── classes.png
│   └── implantacao.png
├── diagramas/
│   ├── _estilos.puml
│   ├── atividades/
│   │   ├── cadastro.puml
│   │   ├── entregas.puml
│   │   ├── estoque.puml
│   │   ├── estoque-sub.puml
│   │   └── vendas.puml
│   ├── estados/
│   │   ├── orcamento.puml
│   │   ├── pedido.puml
│   │   └── reserva.puml
│   ├── classes.puml
│   └── implantacao.puml
└── README.md
```

### Por que essa estrutura?

* **Modularidade e Rastreabilidade no Git:** Cada fluxo de negócio reside em seu próprio arquivo `.puml`. Isso evita arquivos monolíticos, gera *diffs* cirúrgicos a cada commit e isola responsabilidades por domínio (`cadastro`, `estoque`, `vendas`, `entregas`).
* **Centralização Visual (`_estilos.puml`):** Todas as configurações de paleta, alinhamento, raias (*swimlanes*) e destaque de subatividades (`<<subatividade>>`) são herdadas via `!include ../_estilos.puml`, garantindo consistência gráfica em todo o repositório sem duplicação de código.
* **Automação de Build (`assets/`):** Como o GitHub não renderiza arquivos `.puml` nativamente no Markdown, o workflow do GitHub Actions monitora alterações em `diagramas/**/*.puml`, compila os gráficos com PlantUML + Graphviz e versiona as imagens atualizadas em `assets/`, mantendo a documentação sempre sincronizada.

---

## Diagrama de Classes de Referência

* **Código-fonte:** [`classes.puml`](diagramas/classes.puml)
* **Modelo Estrutural:** Define as entidades, perfis de usuário, interfaces e relacionamentos do domínio da **B&J Distribuidora**, servindo como base estrutural para os diagramas comportamentais do repositório.
* **Alinhamento:** Fornece a referência de atributos, operações e assinaturas utilizadas na revisão das transições e ações internas dos diagramas de atividades e de estados.

> **Nota:** Este arquivo consolida e adapta o diagrama de classes do grupo para PlantUML a partir do modelo estrutural fornecido.

<details>
<summary>Visualizar Diagrama — Diagrama de Classes (B&J Distribuidora)</summary>

![Diagrama de Classes - B&J Distribuidora](assets/classes.png)

</details>

---

## Implantação e Infraestrutura

* **Código-fonte:** [`implantacao.puml`](diagramas/implantacao.puml)
* **Topologia em Contêineres:** Representa o acesso dos clientes (`Dispositivo do Usuário`) via `<<HTTPS>>` ao servidor hospedando o `Docker Engine` com os contêineres de interface (`<<HTTP / REST>>`), API em FastAPI/Python e banco PostgreSQL (`<<TCP/IP>>`).
* **Módulos da Aplicação:** Agrupa internamente na API os componentes de cadastros/catálogo, movimentações/auditoria, ordens de compra/venda e relatórios/alertas.

> **Nota:** Este diagrama complementa a modelagem estrutural ([`classes.puml`](diagramas/classes.puml)) e comportamental (`atividades/` e `estados/`) ao detalhar o ambiente de execução e os protocolos de comunicação do sistema da **B&J Distribuidora**.

<details>
<summary>Visualizar Diagrama — Implantação (B&J Distribuidora)</summary>

![Diagrama de Implantação - B&J Distribuidora](assets/implantacao.png)

</details>

---

## Diagrama de Objetos (Instância de Cenário)

* **Código-fonte:** [`objetos.puml`](diagramas/objetos.puml)
* **Instantâneo de Execução:** Exemplifica instâncias concretas das classes definidas em [`classes.puml`](diagramas/classes.puml) no momento em que um orçamento aprovado (`orc2045`) origina uma venda paga via PIX (`venda2045`), com nota fiscal emitida (`nf1024`), saldo reservado já baixado no estoque e entrega em rota (`fila1`).
* **Rastreabilidade de Dados:** Ilustra na prática os valores calculados de itens e descontos, o histórico de movimentações de estoque e os vínculos entre perfis de usuário, cliente e fornecedor.

> **Nota:** Este diagrama representa um corte estático em tempo de execução (*snapshot*) consistente com o estado `Em Rota de Entrega` de [`pedido.puml`](diagramas/estados/pedido.puml) e `Consumida` de [`reserva.puml`](diagramas/estados/reserva.puml).

<details>
<summary>Visualizar Diagrama — Diagrama de Objetos (B&J Distribuidora)</summary>

![Diagrama de Objetos - B&J Distribuidora](assets/objetos.png)

</details>

---

## Etapa 1: Diagramas de Atividades

Os diagramas abaixo modelam os fluxos operacionais e regras de decisão do sistema, divididos por raias de responsabilidade e utilizando subatividades para encapsular rotinas reutilizáveis.

### 1. Movimentação de Estoque

* **Código-fonte:** [`estoque.puml`](diagramas/atividades/estoque.puml) | [`estoque-sub.puml`](diagramas/atividades/estoque-sub.puml)
* **Operações:** Trata **reservar**, **liberar reserva**, **adicionar** e **retirar** a partir do tipo de movimentação informado pelo gestor.
* **Reposição:** Quando falta estoque na reserva, o gestor pode solicitar reposição externa ao fornecedor e prosseguir após o abastecimento.

> **Nota:** O bloco destacado em **Processar Entrada de Estoque** indica uma subatividade reutilizada tanto na reposição quanto na adição direta;  
> consulte [`estoque-sub.puml`](diagramas/atividades/estoque-sub.puml) para ver os passos detalhados dessa subatividade.

<details>
<summary>Visualizar Diagrama — Movimentar Estoque</summary>

![Diagrama de Atividades - Movimentar Estoque](assets/atividades/estoque.png)

</details>

<details>
<summary>Visualizar Subatividade — Processar Entrada de Estoque</summary>

![Subatividade - Processar Entrada de Estoque](assets/atividades/estoque-sub.png)

</details>

### 2. Orçamento e Fechamento de Venda

* **Código-fonte:** [`vendas.puml`](diagramas/atividades/vendas.puml)
* **Disponibilidade e Desconto:** Verifica o estoque (com opção de reposição externa), registra reserva, aplica desconto se houver e envia o orçamento ao cliente.
* **Validade e Reserva:** Após o envio do orçamento ao cliente, a proposta e a reserva de estoque permanecem ativas por até **5 dias**; caso não haja aceite dentro desse prazo, o orçamento é cancelado automaticamente e o saldo reservado retorna ao estoque disponível (`Liberar reserva de estoque`).

> **Nota:** O prazo de **5 dias** aplica-se à validade comercial do orçamento e ao bloqueio de saldo em estoque, evitando indisponibilidade prolongada de mercadorias; já o período de **6 meses** refere-se exclusivamente à retenção histórica dos registros de orçamentos cancelados ou expirados antes de seu expurgo administrativo.

<details>
<summary>Visualizar Diagrama — Orçamento e Fechamento de Venda</summary>

![Diagrama de Atividades - Orçamento e Fechamento de Venda](assets/atividades/vendas.png)

</details>

### 3. Fila de Vendas e Entregas

* **Código-fonte:** [`entregas.puml`](diagramas/atividades/entregas.puml)
* **Organização da Fila:** O gestor consulta as vendas concluídas, ordena por data e prioridade e seleciona o próximo pedido.
* **Despacho:** Se houver entregador disponível, move o pedido para a subfila do entregador até a entrega e confirmação de encerramento; caso contrário, mantém na fila principal.

> **Nota:** Este fluxo parte das vendas já concluídas em [`vendas.puml`](diagramas/atividades/vendas.puml) (após pagamento e emissão da nota fiscal).

<details>
<summary>Visualizar Diagrama — Fila de Vendas e Entregas</summary>

![Diagrama de Atividades - Fila de Vendas e Entregas](assets/atividades/entregas.png)

</details>

### 4. Cadastro e Aprovação de Usuários

* **Código-fonte:** [`cadastro.puml`](diagramas/atividades/cadastro.puml)
* **Solicitação:** O cliente preenche os dados e o perfil desejado no formulário e envia a solicitação.
* **Validação e Retorno:** Gestor ou vendedor valida os dados para ativar o acesso com permissões ou registrar a recusa, notificando o cliente ao final.

> **Nota:** Caso deseje acompanhar como o usuário passa a atuar nos processos comerciais, veja [`vendas.puml`](diagramas/atividades/vendas.puml).

<details>
<summary>Visualizar Diagrama — Cadastro e Aprovação de Usuários</summary>

![Diagrama de Atividades - Cadastro e Aprovação de Usuários](assets/atividades/cadastro.png)

</details>

---

## Etapa 2: Diagramas de Estados

Os diagramas abaixo modelam os ciclos de vida das entidades centrais do domínio comercial e logístico da **B&J Distribuidora**, explicitando comportamentos internos (`entry/`, `do/`, `exit/`) e transições disparadas por eventos e condições de negócio.

### 1. Ciclo de Vida do Orçamento

* **Código-fonte:** [`orcamento.puml`](diagramas/estados/orcamento.puml)
* **Estados e Negociação:** Acompanha a proposta desde `Solicitado` e `Em Elaboração` (onde são verificados os itens e gerado o documento PDF) até `Pendente de Aceite`, momento em que o estoque é reservado.
* **Prazo de Validade (5 Dias) e Encerramento:** Transita para `Aprovado` caso o cliente aceite e o gestor aprove em até **5 dias**, ou encerra em `Cancelado / Expirado` se houver recusa, falta de reposição ou expiração do prazo de 5 dias.

> **Nota:** Ao atingir o estado `Aprovado`, o orçamento serve de gatilho inicial para a geração da venda em [`pedido.puml`](diagramas/estados/pedido.puml); caso encerre em `Cancelado / Expirado`, aciona a liberação do saldo bloqueado refletida em [`reserva.puml`](diagramas/estados/reserva.puml).

<details>
<summary>Visualizar Diagrama — Ciclo de Vida do Orçamento</summary>

![Diagrama de Estados - Ciclo de Vida do Orçamento](assets/estados/orcamento.png)

</details>

---

### 2. Ciclo de Vida da Reserva de Estoque

* **Código-fonte:** [`reserva.puml`](diagramas/estados/reserva.puml)
* **Bloqueio de Saldo (`Ativa`):** Inicia quando o orçamento entra em fase de envio ao cliente (`reservarEstoque`), mantendo a quantidade bloqueada enquanto a proposta aguarda resposta.
* **Destino do Saldo (`Consumida` ou `Liberada`):** Converte-se em `Consumida` com baixa definitiva após a confirmação de pagamento da venda, ou retorna ao saldo disponível como `Liberada` em caso de recusa, cancelamento ou expiração após **5 dias**.

> **Nota:** Este ciclo detalha o comportamento do saldo reservado durante o processo de [`diagramas/atividades/estoque.puml`](diagramas/atividades/estoque.puml) (`[reservar]` e `[liberar reserva]`) e sincroniza a vigência de **5 dias** do orçamento ([`diagramas/estados/orcamento.puml`](diagramas/estados/orcamento.puml)) com o fechamento da venda (distinta da retenção de **6 meses** para histórico de registros).

<details>
<summary>Visualizar Diagrama — Ciclo de Vida da Reserva de Estoque</summary>

![Diagrama de Estados - Ciclo de Vida da Reserva de Estoque](assets/estados/reserva.png)

</details>

---

### 3. Ciclo de Vida da Venda / Pedido

* **Código-fonte:** [`pedido.puml`](diagramas/estados/pedido.puml)
* **Faturamento:** Inicia em `Criada` a partir do orçamento aprovado, avança para `Paga / Aprovada` após confirmação do pagamento e segue para `Faturada (Na Fila Logística)` com a emissão da nota fiscal.
* **Logística e Encerramento:** Entra em `Em Rota de Entrega` ao ser atribuída a um entregador e conclui em `Finalizada` após confirmação da entrega (ou `Cancelada` caso seja interrompida antes do faturamento).

> **Nota:** Este diagrama consolida a transição entre o fechamento comercial ([`vendas.puml`](diagramas/atividades/vendas.puml)) e o despacho na fila logística ([`entregas.puml`](diagramas/atividades/entregas.puml)), alinhando os métodos das classes `Venda`, `NotaFiscal` e `FilaLogistica`.

<details>
<summary>Visualizar Diagrama — Ciclo de Vida da Venda / Pedido</summary>

![Diagrama de Estados - Ciclo de Vida da Venda / Pedido](assets/estados/pedido.png)

</details>

---

## Diagrama de Componentes

* **Código-fonte:** [`componentes.puml`](diagramas/componentes.puml)
* **Arquitetura:** Representa os principais componentes de software da B&J Distribuidora e suas responsabilidades.
* **Comunicação:** Evidencia interfaces fornecidas e consumidas e dependências entre módulos funcionais.

<details>
<summary>Visualizar Diagrama — Componentes (B&J Distribuidora)</summary>

![Diagrama de Componentes - B&J Distribuidora](assets/componentes.png)

</details>

---

## Diagrama de Pacotes

* **Código-fonte:** [`pacotes.puml`](diagramas/pacotes.puml)
* **Organização:** Agrupa os elementos por responsabilidade e área do domínio.
* **Dependências:** Demonstra as relações entre interface, regras de negócio, serviços, infraestrutura e persistência.

<details>
<summary>Visualizar Diagrama — Pacotes (B&J Distribuidora)</summary>

![Diagrama de Pacotes - B&J Distribuidora](assets/pacotes.png)

</details>
