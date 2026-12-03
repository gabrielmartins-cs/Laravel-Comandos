
🚩 COMANDO CRIAR UMA MIGRATION \
php artisan make:migration incluir_coluna_na_tabela_dossie_processamentos

🚩 COMANDO REFRESH MIGRATION \
php artisan migrate:refresh --path=database/migrations/2026_12_03_110426_create_dossie_relatorios_rotina.php

php artisan make:migration create_dossie_relatorios_rotina

C:\Users\gabriel.martins\Desktop\DOSSIE_AUTOMACAO\database\
php artisan migrate --path=database\migrations\2026_12_03_110426_create_dossie_relatorios_rotina.php



🚩 COMANDO  PARA RODAR A MIGRATION \
php artisan migrate --path=database/migrations/2026_09_16_152508_create_tabela_configuracoes_gerais_e_prompt_ia.php \
php artisan migrate --path=database/migrations/2026_09_16_173149_alter_tabela_prompt_ia.php \

🚩 COMANDO  CRIAR MODEL \
php artisan make:model ConfiguracaoGeralInteligenciaArtificial \

🚩 COMANDO  CRIAR UM CONTROLLER \
php artisan make:controller NomeDoController \

🚩INSERIR DADOS:  \
\App\Models\ConfiguracaoGeralInteligenciaArtificial::criarPrompt([
    'prompt' => "Atue como o CÉREBRO PRINCIPAL da defesa jurídica em contestação civil e securitária.\nAbaixo, forneço os FATOS DO PROCESSO extraídos e a lista completa de teses disponíveis no sistema:\n\n=== FATOS DO PROCESSO ===\n{fatos_processo}\n\n=== CATÁLOGO DE TESES DISPONÍVEIS ===\n{teses_para_avaliacao}\n\n=== REGRAS DE SELEÇÃO E ELEGIBILIDADE ===\n1. REGULARIDADE DA CONTRATAÇÃO: Se o autor alegar cobrança indevida, venda casada ou ausência de contratação, SELECIONE OBRIGATORIAMENTE a tese 'DA REGULARIDADE DA CONTRATAÇÃO E DA INEXISTÊNCIA DE VENDA CASADA'.\n2. PRESCRIÇÃO / DECADÊNCIA: Se 'ha_certificado_prescrito' for TRUE ou se 'maior_tempo_decorrido_anos' for maior ou igual a 1, SELECIONE OBRIGATORIAMENTE as teses referentes a PRESCRIÇÃO (ex: Prescrição Trienal/Anual). Avalie cada certificado da lista 'certificados_detalhados'.\n3. RESTITUIÇÃO EM DOBRO: Se houver pedido de devolução/restituição em dobro ou repetição de indébito, SELECIONE OBRIGATORIAMENTE a tese 'DA AUSÊNCIA DE MÁ-FÊ DA SEGURADORA - DESCABIMENTO DA RESTITUIÇÃO EM DOBRO'.\n4. AUSÊNCIA DE PRETENSÃO RESISTIDA: Se 'ausencia_contato_adm' for TRUE ou 'cancelamento_incompleto' for TRUE, SELECIONE OBRIGATORIAMENTE a tese 'DA ATUAÇÃO ADMINISTRATIVA E AUSÊNCIA DE RESISTÊNCIA DA SEGURADORA' (ou nome equivalente no catálogo).\n5. CANCELAMENTO / RESTITUIÇÃO ADMINISTRATIVA: Se 'cancelamento_realizado' for TRUE, SELECIONE OBRIGATORIAMENTE a tese 'DO CANCELAMENTO E DA RESTITUIÇÃO ADMINISTRATIVA'.\n6. ESPECIALIDADE / CDC: Em QUALQUER ação que envolva contratos de seguro regidos pela SUSEP/CNSP ou alegações de CDC, SELECIONE OBRIGATORIAMENTE a tese 'DA IMPOSSIBILIDADE DA INCIDÊNCIA DO CÓDIGO DE DEFESA DO CONSUMIDOR EM RAZÃO DO PRINCÍPIO DA ESPECIALIDADE'.\n7. COAÇÃO (BLOQUEIO RIGOROSO): NUNCA selecione a tese 'DA IMPUGNAÇÃO À ALEGAÇÃO DE COAÇÃO' a menos que 'alega_coacao' seja estritamente TRUE nos fatos.\n8. INGRESSO ESPONTÂNEO CAIXA VIDA: Se 'empresa_responsavel_caixa_vida' === true E 'caixa_vida_no_polo_passivo' === false, SELECIONE OBRIGATORIAMENTE a tese 'INGRESSO ESPONTÂNEO NA LIDE PELA CAIXA VIDA E PREVIDÊNCIA S.A.'. BLOQUEIO ABSOLUTO: Se 'caixa_vida_no_polo_passivo' === true, É PROIBIDO selecionar esta tese.",
    'instrucao' => 'Você é um advogado sênior. Selecione APENAS os IDs das teses aplicáveis ao caso. Retorne APENAS o JSON.',
    'saida' => 'Retorne ESTRITAMENTE um objeto JSON no formato: { "teses_validadas": [id1, id2, id3...] } contendo os IDs numéricos das teses aplicáveis ao caso.',
    'empresa' => 'CVP',
    'identificador' => 'processamentoIa_teses'
]);  \

🚩 exibir tabelas: \
DB::table('dossie_trilha_auditoria')->get(); \
DB::table('dossie_consumo_ia')->get(); \
DB::table('dossie_agentes_ia_por_empresa')->get(); \
DB::table('dossie_gabarito_e_variaveis')->limit(10)->get() \
DB::table('dossie_casos_processados')->get(); \
DB::table('dossie_configuracoes_das_teses')->limit(10)->get()\
DB::table('dossie_teses')->get(); \
DB::table('dossie_regras_por_empresa')->get(); \

DB::table('dossie_relatorios_rotina')->get(); \

DossieRelatoriosRotina.php


Agora o nome das tabelas é: 

dossie_trilha_auditoria
dossie_consumo_ia
dossie_agentes_ia_por_empresa
dossie_gabarito_e_variaveis
dossie_casos_processados
dossie_configuracoes_das_teses
dossie_teses
dossie_regras_por_empresa


tenho essas tabelas no meu projeto laravel com sqlserver
dossie_agentes_ia_por_empresa
dossie_gabarito_e_variaveis
dossie_configuracoes_das_teses
dossie_teses
dossie_regras_por_empresa

gere um arquivo de backup na pasta public em .sql

gere o comando tinker pra isso

$tables = [ 'dossie_teses', 'dossie_configuracoes_das_teses', 'dossie_agentes_ia_por_empresa', 'dossie_gabarito_e_variaveis', 'dossie_regras_por_empresa', ]; $filePath = public_path('backup_dossie_' . date('Y_m_d_His') . '.sql'); $file = fopen($filePath, 'w'); $pdo = DB::connection()->getPdo(); fwrite($file, "-- Backup SQL Server - Gerado em " . date('Y-m-d H:i:s') . "\n\n"); // Força saída imediata no terminal (bypassa o buffer do Tinker) fwrite(STDOUT, "\n=== INICIANDO BACKUP ===\n"); foreach ($tables as $index => $table) { // 1. Contagem rápida $countStmt = $pdo->query("SELECT COUNT_BIG(*) FROM [{$table}] WITH (NOLOCK)"); $total = (int) $countStmt->fetchColumn(); fwrite(STDOUT, "\n[" . ($index + 1) . "/" . count($tables) . "] [{$table}]: {$total} registros encontrados.\n"); if ($total === 0) { fwrite(STDOUT, " -> Tabela vazia, pulando.\n"); continue; } // 2. Busca os dados $stmt = $pdo->query("SELECT * FROM [{$table}] WITH (NOLOCK)"); $firstRow = $stmt->fetch(PDO::FETCH_ASSOC); if (!$firstRow) { continue; } $colsSql = implode(', ', array_map(fn($c) => "[{$c}]", array_keys($firstRow))); fwrite($file, "-- --------------------------------------------------\n"); fwrite($file, "-- Tabela: {$table} ({$total} registros)\n"); fwrite($file, "-- --------------------------------------------------\n"); fwrite($file, "IF OBJECTPROPERTY(OBJECT_ID('{$table}'), 'TableHasIdentity') = 1 SET IDENTITY_INSERT [{$table}] ON;\n\n"); $batch = []; $processed = 0; $currentRow = $firstRow; do { $processed++; $vals = []; foreach ($currentRow as $v) { if ($v === null) { $vals[] = 'NULL'; } elseif (is_int($v) || is_float($v)) { $vals[] = $v; } else { $vals[] = "N'" . str_replace("'", "''", (string) $v) . "'"; } } $batch[] = '(' . implode(', ', $vals) . ')'; // Grava no arquivo e imprime progresso a cada 50 registros if (count($batch) >= 50) { fwrite($file, "INSERT INTO [{$table}] ({$colsSql}) VALUES\n" . implode(",\n", $batch) . ";\n\n"); $batch = []; fwrite(STDOUT, " -> Gravados {$processed} de {$total}...\n"); } } while ($currentRow = $stmt->fetch(PDO::FETCH_ASSOC)); // Grava registros restantes if (!empty($batch)) { fwrite($file, "INSERT INTO [{$table}] ({$colsSql}) VALUES\n" . implode(",\n", $batch) . ";\n\n"); } fwrite($file, "IF OBJECTPROPERTY(OBJECT_ID('{$table}'), 'TableHasIdentity') = 1 SET IDENTITY_INSERT [{$table}] OFF;\n\n"); fwrite(STDOUT, " -> Concluido: {$processed} registros salvos.\n"); } fclose($file); fwrite(STDOUT, "\n=== SUCESSO! ===\nArquivo gerado em:\n{$filePath}\n\n");



🚩 exibir 10 casos: \
DB::table('auditoria_aut_dossie')->limit(10)->get()   \
DB::table('auditoria_aut_dossie') ->orderBy('id', 'desc') ->limit(10) ->get() \
DB::select("SELECT TOP 10 * FROM auditoria_aut_dossie ORDER BY id DESC") \


🚩 exibir ESTRUTURA DA TABELA: \
DB::select("
    SELECT 
        COLUMN_NAME AS Coluna, 
        DATA_TYPE AS Tipo, 
        CHARACTER_MAXIMUM_LENGTH AS TamanhoMaximo, 
        IS_NULLABLE AS AceitaNulo
    FROM INFORMATION_SCHEMA.COLUMNS 
    WHERE TABLE_NAME = 'auditoria_aut_dossie'
"); \\

🚩 LISTAR USUÁRIOS \
DB::table('users')->get() \
DB::select("SELECT * FROM users WHERE usuario LIKE '%Gabriel.martins%'") 

🚩 SALVAR O RESULTADO DO COMANDO DENTRO DE UMA PASTA EM UM JSON \
file_put_contents(resource_path('views/dossie/prompts.json'), DB::table('prompt_ia')->get()->toJson(JSON_PRETTY_PRINT)) \
file_put_contents(public_path('automacao_dossie/prompts.json'), DB::table('prompt_ia_')->get()->toJson(JSON_PRETTY_PRINT)) \

🚩TODAS AS TESES DO BANCO \
file_put_contents(public_path('automacao_dossie/todas_as_teses_do_banco.json'), DB::table('teses_formatadas')->get()->toJson(JSON_PRETTY_PRINT)) \

🚩PEGAR SÓ AS TESES DA CSH2 \
file_put_contents(public_path('automacao_dossie/teses_da_csh2.json'), DB::table('dossie_teses')->whereIn('numero_tese', DB::table('dossie_configuracoes_das_teses')->where('empresa', 'CSH2')->pluck('numero_tese'))->get()->toJson(JSON_PRETTY_PRINT));

🚩PEGAR O GABARITO SÓ DAS TESES DA CSH2 \
file_put_contents(public_path('automacao_dossie/gabarito_csh2.json'), DB::table('dossie_gabarito_e_variaveis')->where('empresa', 'CSH2')->get()->toJson(JSON_PRETTY_PRINT));

🚩PEGAR O COMANDO DAS TESES DA CSH2 \
file_put_contents(public_path('automacao_dossie/comando_teses_csh2.json'), DB::table('dossie_configuracoes_das_teses')->where('empresa', 'CSH2')->get()->toJson(JSON_PRETTY_PRINT));

🚩CRIAR UM SERVIDOR EM OUTRA PORTA \
php artisan serve --port=8081 \
🚩CRIAR UM HOST NA REDE \
php artisan serve --host=0.0.0.0

🚩MATA AS TAREFAS DO PHP \
taskkill /F /IM php.exe  \

🚩ALTERAR PARA OUTRA BRANCH \
git fetch origin  \
git checkout novas_empresas  \








