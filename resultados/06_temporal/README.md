# Modelo temporal (2024 → 2025)

Saídas do notebook `notebooks/05_modelo_temporal.ipynb`. Resposta ao pedido de pipeline preditivo (ano t-1 → t) e de busca de hiperparâmetros.

## Desenho
- **Preditoras:** Censo Escolar e Indicadores Educacionais de **2024**; INSE 2023, UF, rede e localização.
- **Alvo:** abandono de **2025**, com os mesmos limiares do relatório (ensino médio ≥ P80 = 4,4%; anos finais ≥ P80 = 1,8%; anos iniciais taxa > 0).
- **Validação:** cruzada agrupada por município, 5 dobras. Métrica principal: PR-AUC.
- **Régua de comparação:** a regra "a escola teve abandono alto em 2024".
- **Cenários:** com e sem o abandono de 2024 como variável. Aprovação e reprovação não entram.

## Arquivos
| Arquivo | Conteúdo |
|---|---|
| `01_cobertura.csv` | Escolas de 2025 com dados de 2024 |
| `02_comparacao_temporal.csv` | PR-AUC, ROC-AUC e precisão nos 10% de maior risco, por etapa, modelo e cenário |
| `03_busca_sem_abandono_2024.csv` | Busca de hiperparâmetros, cenário sem o abandono de 2024 |
| `03_busca_com_abandono_2024.csv` | Busca de hiperparâmetros, cenário com o abandono de 2024 |

## Dados necessários (não estão no repositório)
Baixar do [portal do Inep](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos) a edição **2024** e colocar na pasta `DATASYNC_dados_2024` do Google Drive:
- Microdados do Censo Escolar da Educação Básica 2024
- Indicadores por escola: AFD, ATU, DSU, HAD, ICG, IED, IRD e TDI
- Taxas de rendimento por escola

## Limitações
- Um único par de anos (2024 → 2025); não demonstra estabilidade em outros anos.
- O Censo 2024 não traz matrícula noturna por etapa; usou-se a proporção noturna da escola inteira (`QT_MAT_BAS_N / QT_MAT_BAS`).
- Escolas sem dados em 2024 ficaram de fora (1,1% a 2,6%).
- A busca de hiperparâmetros foi pequena (6 configurações aleatórias por modelo; 20% dos municípios reservados para teste).
- Usar o abandono do ano anterior melhora o desempenho, mas faz o modelo se apoiar no histórico da escola. Os resultados descrevem associação entre escolas, sem apontar causas.

