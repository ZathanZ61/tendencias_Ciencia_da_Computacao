# 07 — Reflexão sobre os aprendizados (A1)

**Disciplina:** Tendências em Ciência da Computação
**Integrante:** Nathan Ferreira dos Santos

## 1. O que mudou na forma de usar IA

No começo da disciplina, a pergunta era "o que a IA responde". Ao final, a pergunta passou a ser "como verifico o que ela respondeu". A diferença parece pequena, mas mudou o modo de escrever prompts, de revisar código e de documentar resultados.

## 2. Aprendizados por unidade

| Unidade | Aprendizado central |
|---|---|
| I — Fundamentos e prompt | Prompt estruturado com papel, contexto, restrições e formato produz resposta mais útil; a resposta ainda precisa ser validada |
| II — Programação assistida | Código que executa não é código correto; testar limite e entrada inválida é parte do trabalho |
| III — Low Code/No Code | Ferramenta visual acelera a montagem, mas não substitui entender a lógica nem definir escopo |
| IV — Agentes e ética | Agente bom é agente com limite: não inventa dado, não afirma ação concluída e mantém revisão humana |

## 3. O que o projeto de triagem ensinou sobre validação

A lição mais concreta veio da distinção entre o que está documentado e o que está comprovado. A arquitetura descreve classificação por IA, registro em planilha, notificação e chatbot. As execuções relatadas em 27/11/2026 comprovam duas aberturas de chamado e o recebimento do e-mail de confirmação. Depois, Douglas confirmou ao estudante que a gravação no Google Sheets, o alerta interno de prioridade alta e os workflows no n8n estão funcionando. Essa confirmação não comprova os demais cenários da matriz nem a exportação e o versionamento dos fluxos no Git; o chatbot também não foi implementado nem testado nesta entrega.

Documentar essa diferença foi mais trabalhoso do que escrever que "o sistema funciona", e é o que torna o registro confiável.

## 4. Erros corrigidos no percurso

- Atribuir à Unidade III recursos que só existiram na Unidade IV, o que confundia o escopo das duas etapas.
- Descrever cenários de teste como se tivessem sido executados, quando eram apenas critérios recomendados.
- Deixar documentos duplicados e links apontando para pastas que não existem mais.

## 5. O que eu faria diferente

1. Registrar a evidência no momento da execução, e não depois, quando o contexto já se perdeu.
2. Exportar e versionar os workflows do n8n, sem credenciais, junto com a documentação.
3. Combinar com o grupo, antes do desenvolvimento, quais cenários precisam de evidência para serem considerados concluídos.
4. Separar, desde o início, o que é entrega da disciplina e o que é implementação do projeto colaborativo.

## 6. Declaração de uso de IA

Ferramentas de IA foram usadas para apoiar a escrita, a revisão de código e a organização dos documentos. O conteúdo foi conferido, testado quando aplicável e ajustado antes da entrega. A responsabilidade pelo que está publicado é do estudante.

## 7. Conclusão

Sair da disciplina sabendo pedir algo à IA é pouco. O aprendizado que fica é saber definir o que seria uma resposta aceitável, testar antes de acreditar e documentar apenas o que pode ser comprovado.
