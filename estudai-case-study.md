# Estudaí | Agente de IA e automação de planejamento educacional

**Projeto autoral de Guilherme Moura • IA aplicada • APIs • Desenvolvimento full stack**

O Estudaí nasceu de um problema prático: estudantes e concurseiros precisam transformar objetivos, conteúdos e disponibilidade de tempo em um plano executável. A proposta é automatizar parte desse planejamento e acompanhar o estudante com um tutor inteligente.

O projeto é desenvolvido de forma iterativa, com apoio de ferramentas de IA no desenvolvimento. O código-fonte da aplicação comercial permanece privado. Este estudo de caso documenta a solução em alto nível e resultados de testes de desenvolvimento, sem expor dados pessoais ou detalhes operacionais sensíveis.

## Problema → solução

| Necessidade | Solução |
|---|---|
| Definir o que estudar e em que ordem | Perfil de aprendizagem e diagnóstico com LLM, identificando conhecimentos, lacunas e prioridades |
| Organizar uma rotina compatível com o tempo disponível | Geração de um plano estruturado por semana, com atividades, duração estimada e critérios de conclusão |
| Tirar dúvidas durante a execução do plano | Tutor conversacional com LangChain e histórico de mensagens |
| Acompanhar a rotina fora do aplicativo | Organização do planejamento com integração ao calendário |

## Arquitetura conceitual

```mermaid
flowchart LR
    A["Estudante"] --> B["Interface React / TypeScript"]
    B --> C["API FastAPI / Python"]
    C --> D["Perfil e planejamento"]
    C --> E["Tutor de IA"]
    D --> F["LangChain / API de LLM"]
    E --> F
    C <--> G["Banco de dados relacional"]
    D --> H["Plano estruturado de estudos"]
    H --> B
    E --> B
```

Diagrama simplificado dos componentes do projeto, não da infraestrutura de produção.

### Tecnologias utilizadas

- **Frontend:** React, TypeScript, Vite.
- **Backend:** Python, FastAPI, Pydantic e APIs REST.
- **IA aplicada:** LangChain e integração com modelos via Groq.
- **Persistência:** banco relacional (SQLite na fase inicial de desenvolvimento).
- **Validação:** Swagger/OpenAPI, inspeção das requisições HTTP, validação TypeScript e testes funcionais.

## Evidências de desenvolvimento

### Caso 1: geração e validação de um plano de estudos

Em um teste de desenvolvimento, usei um perfil com limite de **5 horas de estudo por semana**. A API retornou um plano de quatro semanas com tarefas e critérios de conclusão verificáveis.

| Semana | Tempo planejado | Limite |
|---|---:|---:|
| 1 | 240 min | 300 min |
| 2 | 270 min | 300 min |
| 3 | 240 min | 300 min |
| 4 | 240 min | 300 min |

**Resultado observado:** quatro de quatro semanas ficaram dentro do limite de tempo. Também corrigi a associação do plano ao perfil solicitado e a propagação da data-alvo na resposta da API. Esse teste verificou um primeiro ciclo de quatro semanas, não a cobertura completa até a data-alvo.

### Caso 2: diagnóstico de integração do tutor de IA

**Problema:** a API retornava mensagens, mas a interface mantinha o título genérico da conversa em vez de atualizar o título correspondente.

**Investigação e solução:** inspecionei o retorno da API e as chamadas de rede, ajustei o tratamento da resposta e a comparação dos identificadores da conversa no frontend, e validei a atualização pela API.

**Resultado observado:** a atualização do título funcionou em duas de duas tentativas no teste de desenvolvimento. Após recarregar a página, os títulos e o histórico permaneceram disponíveis. A validação TypeScript também foi concluída sem erro nesse ciclo.

## Minha contribuição e aprendizados

- Estruturei funcionalidades a partir do problema de negócio e do fluxo do usuário.
- Trabalhei na integração entre interface, API, persistência e modelo de linguagem.
- Investiguei discrepâncias entre a resposta do backend e o estado do frontend.
- Realizei testes incrementais, verificando se o resultado atendia aos requisitos e se os dados continuavam disponíveis.

## Como essa experiência se aplica a automações empresariais

O mesmo padrão de entrada de dados, análise por LLM, saída estruturada, validação e persistência pode ser adaptado a processos como triagem de solicitações, classificação de leads e apoio à operação. Em um piloto empresarial, começaria por um fluxo bem delimitado, com supervisão humana e indicadores comparados antes e depois da implementação.

**Limites:** os resultados apresentados são de testes funcionais em desenvolvimento. Não representam métricas de economia de tempo, conversão, receita ou volume comercial. Meu objetivo é tornar a solução cada vez mais robusta e mensurável.

---

[Voltar ao perfil de Guilherme Moura](https://github.com/mouragui)
