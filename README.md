Gerador de Relatórios e Recibos de RPA (Excel)
Este projeto consiste em uma ferramenta desenvolvida em Excel para automação e gestão de pagamentos via RPA (Recibo de Pagamento de Autônomo). Ele permite o controle mensal detalhado de prestadores de serviço, cálculo automático de tributos (INSS) e consolidação em um resumo anual.

📌 Funcionalidades
Lançamento Mensal: Registro de serviços com campos para data, nome, CPF e valor bruto.

Cálculo Automático de Tributos: Aplicação dinâmica de alíquotas de INSS (Autônomo e Patronal/Empresa).

Gestão de Fluxo de Caixa: Cálculo automático do Valor Líquido a Pagar por prestador.

Resumo Anual: Consolidação automática dos dados mensais para visualização do acumulado anual de gastos e impostos.

Escalabilidade: Estrutura preparada para fácil adaptação de novas alíquotas e meses.

📊 Estrutura do Arquivo
O arquivo está organizado em abas para garantir a separação de responsabilidades e clareza dos dados:

RPA-set2025 (e meses subsequentes): Lançamentos individuais. Contém uma tabela de referência para alíquotas (ex: 11% para o autônomo e 20% para a empresa).

RPA-Ano2025: Painel consolidado que soma os valores de serviços, descontos e totais pagos ao longo do ano corrente.

🛠️ Tecnologias e Conceitos Utilizados
Excel Avançado: Uso de fórmulas de busca, soma condicional e referências estruturadas.

Finanças/Contabilidade: Cálculo de encargos sobre folha de pagamento de autônomos.

Arquitetura de Dados: Organização de planilhas visando a integridade e a facilidade de auditoria dos dados.

🚀 Como usar
Faça o download do arquivo .xlsx.

Na aba do mês correspondente, insira os dados do prestador e o Valor do Serviço.

Certifique-se de que a Tabela de Alíquota do INSS está atualizada conforme a legislação vigente.

O sistema calculará automaticamente o desconto e o valor final.

Verifique a aba de Resumo Anual para acompanhar o impacto financeiro total no período.

⚖️ Contexto Legal (Brasil)
Este projeto foi desenvolvido considerando as normas da legislação tributária brasileira para contratação de autônomos, facilitando o cumprimento das obrigações acessórias e o controle de retenções na fonte.
