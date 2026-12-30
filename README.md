# Uashington de Souza Nunes

**Desenvolvedor Full Stack · PHP, Laravel e PostgreSQL**

Desenvolvo sistemas para gestão pública, contratos e finanças. Trabalho com PHP e Laravel desde 2017. Na DeltaKron, acompanho os projetos desde a análise das regras de negócio até a implantação em produção.

Também sou professor universitário. Nas aulas de sistemas distribuídos e desenvolvimento seguro, trabalho com APIs REST em Laravel, autenticação e controle de acesso.

## Projetos e contribuições

**Gestão de contratos públicos e privados · DeltaKron**  
Implementei a rotina que calcula o valor mensal dos serviços a partir das medições de cada contrato. Modelei os dados em MySQL e desenvolvi as telas de gestão documental com Laravel, Livewire, Filament e Tailwind CSS.

**Sistemas de gestão pública · Mercato Assessoria**  
Desenvolvi regras de negócio em PHP e Laravel, interfaces com Vue.js e JavaScript e consultas SQL em PostgreSQL e Firebird.

**ERP financeiro · DeltaKron**  
Implementei o rateio de descontos e acréscimos em contas a pagar e a receber. Usei testes automatizados para conferir se a soma das parcelas correspondia ao valor total do lançamento.

<details>
<summary>Exemplo de teste de rateio com valores fictícios</summary>

Como distribuir um desconto de R$ 10,00 em três parcelas sem perder um centavo no arredondamento?

Neste exemplo, a divisão é feita em centavos. As primeiras parcelas recebem um centavo adicional enquanto houver resto.

| Desconto | Parcelas | Distribuição esperada |
| ---: | ---: | :--- |
| R$ 10,00 | 3 | R$ 3,34 + R$ 3,33 + R$ 3,33 |
| R$ 0,02 | 3 | R$ 0,01 + R$ 0,01 + R$ 0,00 |
| R$ 12,00 | 3 | R$ 4,00 + R$ 4,00 + R$ 4,00 |

Em cada cenário, o teste deve conferir o número de parcelas, a soma dos descontos e a diferença máxima de um centavo entre os valores distribuídos.

</details>

## Tecnologias

- **Back-end** · PHP, Laravel, Eloquent ORM, APIs REST e arquitetura MVC
- **Front-end** · JavaScript, Vue.js, Blade, Livewire, Filament, HTML5 e Tailwind CSS
- **Dados** · PostgreSQL, MySQL, MariaDB, Oracle e Firebird
- **Desenvolvimento e implantação** · Git, GitHub, Composer, testes automatizados, VPS e CloudPanel

[DeltaKron Transformação Digital](https://www.deltakron.com.br/) · [Currículo Lattes](http://lattes.cnpq.br/0758209125339044)
