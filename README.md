# Javis — banco de dados para editor de vídeo com IA

Esquema SQLite local para um editor de vídeo não destrutivo. Ele guarda projetos,
sequências/timelines, mídia importada, faixas, clipes, efeitos, keyframes,
transições, legendas, marcadores, tarefas de IA e exportações. Os arquivos de
vídeo e áudio ficam no disco; o banco guarda seus caminhos e metadados.

## Requisitos

- SQLite 3.37 ou superior.
- A aplicação deve habilitar chaves estrangeiras em **cada conexão**:
  `PRAGMA foreign_keys = ON;`.
- Gere IDs no aplicativo (UUID ou ULID recomendado).

## Criar o banco

```sh
sqlite3 database/javis.db < database/schema.sql
```

O esquema é versionado na tabela `schema_version` (versão inicial `1`). Ao
alterar o banco em versões futuras, crie migrações incrementais em vez de
reaplicar o esquema inicial sobre bancos existentes.

## Como o modelo funciona

- **projects** contém os projetos; cada projeto pode ter várias **sequences**,
  cada uma com resolução, taxa de quadros racional (`fps_num / fps_den`) e
  frequência de áudio.
- **media_assets** registra referências aos arquivos originais e proxies, além
  de metadados técnicos. `uri` pode ser um caminho local ou URI gerenciada pelo
  aplicativo.
- **tracks** organizam a timeline. **clips** referenciam opcionalmente um
  arquivo de mídia e armazenam posição e duração em frames, intervalo de origem,
  velocidade e transformações.
- **clip_effects**, **keyframes** e **transitions** guardam parâmetros editáveis
  sem alterar a mídia original. Campos `*_json` aceitam objetos JSON serializados
  pela aplicação.
- **captions** e **markers** armazenam legendas e pontos de referência na
  sequência, em frames.
- **ai_jobs** registra operações de IA e seus estados, entradas, saídas e erros;
  **ai_job_assets** associa arquivos de entrada, saída ou referência.
- **export_profiles** guarda predefinições; **exports** acompanha cada render,
  progresso e resultado.

## Notas de implementação

- Frames são inteiros relativos à sequência; evite armazenar tempo de timeline
  como `float`. Converta para segundos usando a taxa racional da sequência.
- Atualize `updated_at` pela aplicação sempre que salvar alterações em projetos,
  sequências, faixas ou clipes.
- Guarde os arquivos de mídia fora do SQLite e trate proxies/cache como
  regeneráveis. Remova caminhos ou arquivos apenas com a política de limpeza da
  aplicação.
- `input_json`, `output_json` e os campos de parâmetros são texto JSON para
  manter compatibilidade entre builds do SQLite; valide-os na aplicação.
