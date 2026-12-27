# Speak Yourself English

**Como organizar uma escola online quando quem dá aula também cuida da administração?** Desenvolvi o sistema para reunir matrícula, agenda, frequência e mensalidades em um só lugar.

*Capturas da versão de demonstração de novembro de 2026. Todos os nomes, horários e valores são fictícios.*

![Gestão mensal da escola com matrículas, recebimentos e horários por professora](gestao.png)

<details>
<summary>Ver a gestão no celular</summary>

<img src="gestao-mobile.png" width="275" alt="Gestão mensal no celular com os indicadores em duas colunas">

</details>

<details>
<summary>Ver a agenda do dia e as pendências da administração</summary>

![Início com aulas de demonstração e atalhos para as pendências](inicio.png)

</details>

![Matrícula, agendamento de aula individual e registro de frequência](fluxo.svg)

## Uma aula na rotina da escola

1. A administração registra a matrícula e identifica quem será responsável pelo pagamento.
2. A equipe define a professora e o horário. A agenda organiza as aulas e permite consultar a programação.
3. A professora registra a frequência. A equipe pode consultar o histórico sem precisar procurar a informação em conversas.
4. O financeiro acompanha cobranças por período e prepara o recibo do pagamento.

## Por que separar aluno e pagador?

![O aluno participa das aulas e o pagador é identificado no recibo](detalhe.svg)

Uma pessoa pode contratar aulas para outra. Se a escola mantiver apenas um nome no cadastro, o recibo pode sair em nome de quem assistiu à aula. O sistema trata os dois papéis separadamente e usa os dados do pagador na geração do PDF.

## Decisões técnicas

| Área | Implementação |
| --- | --- |
| Aplicação web | Next.js, React e TypeScript para as telas e operações do servidor |
| Interface | Tailwind CSS, Base UI e Lucide |
| Dados | PostgreSQL com Prisma para relacionar matrículas, aulas e cobranças |
| Acesso | Better Auth para autenticação e regras de acesso da aplicação por perfil |
| Documentos | pdf-lib para montar recibos em PDF |
| E-mail | Integração com Gmail via OAuth para o fluxo de recibos |

Este repositório apresenta o produto. O código-fonte, os documentos e os dados da escola permanecem privados.
