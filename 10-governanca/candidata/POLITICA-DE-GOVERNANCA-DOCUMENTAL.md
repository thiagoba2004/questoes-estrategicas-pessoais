# Política de governança documental

- Identificador: QEP-GOV-001
- Versão: 0.1.0
- Estado: candidata
- Elaboração: 2026-12-26
- Aprovação: pendente
- Referência superior: [instruções aprovadas](../vigente/INSTRUCOES.md).

## 1. Autoridade e finalidade

A separação física candidata, vigente e histórico já foi determinada pelo titular. As regras adicionais desta proposta não alteram a missão ou as instruções vigentes até sua aprovação. O titular é autoridade de aprovação; a IA elabora, revisa, compara e executa alterações autorizadas, sem aprovar normas por conta própria.

## 2. Classes documentais

- Normativos: instruções, políticas, protocolos obrigatórios, princípios e definições expressamente adotados.
- Fundadores: identidade, objeto e missão; normativos quando aprovados, com preservação da fonte original.
- Investigativos: estudos, hipóteses, notas e bibliografia, sem autoridade normativa por si.
- Registros: changelog, inventários e decisões ocorridas, sem criar normas implicitamente.

Famílias normativas usam candidata/, vigente/ e histórico/. A raiz contém índices e registros informativos, não cópias concorrentes de normas. Criar famílias apenas quando necessário.

## 3. Ciclo de vida

| Estado | Significado | Transição |
|---|---|---|
| candidata | Proposta ou revisão em análise | Promoção mediante aprovação expressa; abandono registrado |
| vigente | Aprovado e aplicável | Substituição ou revogação expressa |
| histórico | Versão antes vigente | Consulta; eventual reapresentação como nova candidata |

Commit, inclusão em main ou revisão técnica não equivalem a aprovação. Candidata rejeitada não é norma anteriormente vigente; registrar a rejeição e preservar a rastreabilidade pelo Git. Não promover por inferência.

## 4. Identificação e versionamento

Novas normas indicam identificador estável, título, versão, estado, data, proveniência, relação com normas superiores e aprovação. Na promoção, registrar início da vigência e decisão autorizadora; na substituição, fim da vigência e sucessor. As instruções integrais aprovadas são preservadas sem alterações; sua condição consta do índice e changelog.

Convenção proposta: 0.x para candidatas iniciais, 1.0.0 na primeira aprovação; incrementos maiores para alterações substanciais, menores para ampliações compatíveis e correções para ajustes não substantivos. Preservar versão anterior com identificação inequívoca. Distinguir data de registro e de vigência; não retroagir efeitos ou inventar aprovação.

## 5. Revisão e promoção

1. Verificar escopo, versão atual e autorização.
2. Elaborar candidata com justificativa, mudanças, impactos e dependências.
3. Examinar consistência com os vigentes e conflitos.
4. Obter aprovação expressa sobre versão identificável.
5. Arquivar versão substituída, promover aprovada e atualizar decisão, índice e changelog em conjunto coerente.
6. Verificar arquivos e commit; comunicar limitações.

Conflitos normativos devem ser encaminhados ao titular, sem inventar hierarquia; preservar o bloqueio de escopo e regras superiores aplicáveis.

## 6. GitHub e privacidade

Consultar árvore real antes de editar; não sobrescrever alterações concorrentes ou reescrever histórico. Preferir commits coerentes e descritivos. Marcadores .gitkeep mantêm pastas obrigatórias vazias e podem ser removidos quando houver conteúdo efetivo. Não criar documentos fictícios, testes ilustrativos ou pastas temáticas especulativas.

Publicar somente patrimônio teórico e institucional apropriado a repositório público. Excluir relatos pessoais, dados sensíveis, segredos e credenciais; não transferir históricos externos. Memória exclusiva depende da configuração do ChatGPT e não se presume habilitada.

## 7. Aprovação

Validar compatibilidade com instruções, clareza decisória, separação de estados, rastreabilidade e confidencialidade. Até aprovação expressa, somente as determinações já expressas pelo titular e as instruções aprovadas são vinculantes.
