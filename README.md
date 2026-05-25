# PROJETO_GABI



GABI
Genesis AI Builder Intelligence

Assistente Inteligente de Geração Automática de Robôs RPA
para a Plataforma RoboEasy Genesis


Versão 1.0  |  RoboEasy  |  25/05/2026
 
1. Visão Geral do Projeto
A GABI (Genesis AI Builder Intelligence) é um assistente inteligente desenvolvido para a plataforma RoboEasy, capaz de interpretar especificações técnicas de projetos RPA e gerar automaticamente a estrutura completa dos robôs no padrão RoboGenessis.

1.1 Objetivo
Transformar o processo de desenvolvimento RPA da RoboEasy de low-code para Vibe Coding, onde o desenvolvedor envia a especificação técnica e a IA monta automaticamente a estrutura completa do robô, cabendo ao dev apenas configurar os parâmetros específicos.

1.2 Fases do Projeto
Fase	Descrição	Status
Fase 1	Mapeamento completo dos componentes do RoboGenessis	Concluído ✅
Fase 2	Construção da base de conhecimento no Neo4j	Em andamento
Fase 3	Construção do fluxo da GABI no Langflow	Planejado
Fase 4	IA lê spec e gera estrutura do robô automaticamente	Planejado
Fase 5	IA gera código quase pronto dentro dos componentes	Planejado

2. Stack Tecnológica
Tecnologia	Função	Justificativa
RoboGenessis Studio	Plataforma RPA de execução	Sistema proprietário da RoboEasy
Langflow	Orquestração de fluxos de IA	Visual, low-code, integra LangChain
Neo4j	Banco de dados grafo	Representa relações entre componentes
Claude (Anthropic)	LLM principal da GABI	Melhor compreensão de contexto técnico
OpenAI	LLM alternativo	Fallback quando necessário
Python	Scripts e automações	Ecossistema rico para IA

3. Arquitetura da GABI
O fluxo da GABI funciona da seguinte forma:

Etapa	Descrição
1. Entrada	Dev envia especificação técnica (PDF ou texto) para a GABI
2. Leitura	A IA lê e interpreta a especificação usando OCR/PDF + LLM
3. Consulta	A GABI consulta a base de conhecimento no Neo4j para identificar componentes necessários
4. Geração	A IA monta a estrutura completa do robô no padrão RoboGenessis
5. Saída	Dev recebe a estrutura pronta e só precisa configurar os parâmetros
6. Fase 2	Código quase pronto gerado automaticamente dentro de cada componente

4. Padrão RoboGenessis
4.1 Estrutura de Rotinas
Todo robô no RoboGenessis segue uma estrutura padronizada:
Rotina	Descrição
Início	Ponto de entrada — chama Global, Validações e Processo Principal
Global	Variáveis globais, estruturas de dados e grids padrão
Validações Iniciais	Autenticação, parâmetros e diretórios de log
Validações Iniciais - Subrotinas	Subrotinas numeradas (2.1, 2.2, 2.3...)
Processo Principal	Lógica core do negócio
Processo Principal - Subrotinas	Subrotinas específicas do negócio
[Método] Validar Diretório	Método utilitário reutilizável
[Método] Inicializar Rotina	Inicia cronômetro e registra no Grid de Log
[Método] Finalizar Rotina	Para cronômetro e registra no Grid de Log
[Método] Tratar Erros	Tratamento padronizado de erros
[Método] Enviar E-mail	Envio via Office 365 com suporte a anexos
[Método] Atualizar BI	Integração com Power BI via API
Rotina Modelo	Template base para novas rotinas

4.2 Padrão Try/Catch/Finally
Toda subrotina segue obrigatoriamente este padrão:
Bloco	Componentes Obrigatórios
Antes do Try	Declarar Variáveis + Resetar Variáveis de Rotina
Try	Inicializar Rotina → Lógica específica → Confirmar Sucesso/Erro
Catch	Confirmar Erro na Rotina
Finally	Finalizar Rotina

4.3 Códigos de Retorno Padrão
Código	Significado
RPA001	Sucesso — execução concluída com êxito
Outro código	Erro — execução com falha (código customizado por rotina)

5. Mapeamento Completo de Componentes
Total de 400+ componentes mapeados em 39 famílias:

Família	Qtd	Principais Componentes
Ações Globais	9	Aguardar, Buscar Resultado Componente, Caixa de Mensagem, Caixa de Pergunta, Caixa de Seleção... (+4)
Arquivos	11	Alterar Extensão, Buscar Arquivo Mais Recente, Buscar Arquivos, Buscar Pasta Mais Recente, Converter Arquivo para Base64... (+7)
AWS EC2	5	Conexão, Desconectar, Iniciar Instância, Parar Instância, Status da Instância
AWS S3	7	Conexão, Desconectar, Download, Listar Arquivos e Pastas, Excluir... (+2)
Banco de Dados	17	Access, Comando SQL, Chamar Procedure SQL Server, Converter Excel para SQLite, Converter Tabela para SQLite... (+11)
Blocos de Comandos	16	Atribuir Valor Variável, Catch, Chamar Rotina, Código HTML, Código Livre... (+11)
CSV / Compactação / Cofre	7	Buscar um dado do cofre, Compactar arquivos, Descompactar arquivos, Buscar e Substituir CSV, Criar CSV... (+2)
Grids / Gráficos / Datas	12	Barra de Progresso, Criar Gráfico, Inserir Dados Gráfico, Atualizar Linha Grid, Criar Grid... (+7)
DFe / NFe	5	Baixar NFe em XML, Configurar Serviço NFe, Gerador DACTe (PDF), Gerador DANFe (PDF), Iniciar Navegador Dolphin
E-mail	5	Condições de Leitura, Configurar E-mail, Encaminhar E-mail, Enviar E-mail, Mover E-mail
Outlook	6	Configurar Conta Outlook, Enviar E-mail, Ler E-mail, Limpar Caixa, Responder E-mail... (+1)
ERP / SAP	13	Abrir SAP, Buscar Grid, Chamar Transação, Clicar em Elemento, Digitar no Campo... (+8)
TOTVS / Datasul	3	Abrir Totvs Datasul, Exportar Excel, Selecionar Registro do Grid
Excel	32	Abrir Excel, Adicionar Gráfico, Auto Ajuste Coluna, Busca Primeira Linha, Busca Última Linha... (+26)
Tabela Dinâmica	4	Criar Tabela Dinâmica, Manipular Dados na Tabela Dinâmica, Selecionar Tabela Dinâmica, Varrer Dados Excel
FTP	6	Deletar Arquivo, Download de Arquivo, Listar Arquivos, Login FTP, Renomear Arquivo... (+1)
GitHub / Git	8	Alterar Usuário/E-mail, Clonar Repositório, Informação do Usuário Git, Init, Log... (+3)
Google Cloud Storage	3	Autenticação, Listar Arquivos, Upload
Google Drive API	2	Autenticação Google Cloud, Obter Itens do Drive
Google Maps	1	Informação entre dois endereços
Google Sheets API	10	Acrescentar Informação, Atualizar Planilha, Autenticação, Buscar Células por Valor, Criar Nova Aba... (+5)
Inteligência Artificial	5	Prompt de Texto Claude (LLM), Natural Language Understanding (IBM), Prompt de Texto OpenAI (LLM), PDF - Extrair com IA, Texto - Extrair com IA
Internet / Selenium	19	Abrir Navegador, Abrir Nova Aba, Ação em Elementos, Ações Globais, Atualizar Navegador... (+14)
Puppeteer	19	Abrir Navegador, Abrir Nova Aba, Ação em Elementos, Alterar Diretório de Download, Atualizar Navegador... (+14)
JSON	8	Converter Texto para Json, Converter Texto para Lista Json, Criar Variável Json, Declarar Lista Json, Inserir Dados na Lista Json... (+3)
Lista	7	Classificar Lista, Converter Lista para JSON, Criar Filtro de Lista, Inserir Dados na Lista, Inverter Lista... (+2)
Microsoft / Office 365	6	Alterar Campo (AD), Autenticar Usuário (AD), Excluir Usuário (AD), Configurar Office 365, Enviar E-mail... (+1)
OCR	5	Extrair Dados Documento, Clicar Texto (OCR), Extrair Texto de Imagem, Configurar Extração PDF (OCR), Extrair Dados PDF (OCR)
Orquestrador	8	Autenticação, Busca Resultado, Busca Status, Buscar Dados Grid, Deletar Linha pelo ID... (+3)
Pastas	9	Abrir Pasta, Buscar Pastas, Copiar Pasta, Criar Pasta, Eliminar Pasta... (+4)
PDF	11	Comprimir PDF, Converter Imagem para PDF, Criptografar PDF, Descriptografar PDF, Juntar PDFs... (+6)
PowerPoint	8	Abrir PPT, Adicionar Imagem, Criar PPT, Duplicar Slide, Exportar para PDF... (+3)
Robôs Prontos	7	Banco Central, Consulta Cadastro DFE, Correios, Receita Federal, Simples Nacional... (+2)
SharePoint	4	Configurar SharePoint, Informações do Site, Informações da Lista, Listar Listas do Site
Tabela de Dados	10	Carregar Arquivo, Classificar Tabela, Criar Filtro na Tabela, Criar Tabela, Exportar... (+5)
Teclado e Mouse	3	Mouse, Obter Posição do Mouse, Teclado
Texto	18	Busca Posição do Texto, Buscar e Substituir, Converter Base64 para Arquivo, Converter Texto para Inteiro, Criar Texto... (+13)
Tradução / APIs HTTP	7	Tradutor da IBM, Tradutor do Azure, Tradutor do Google, Consulta CEP, Consulta CNPJ... (+2)
Windows	40	Abrir Programa, Ações no Campo, Área de Trabalho, Buscar Cor de Elemento, Buscar Grid... (+35)
Word	11	Abrir Word, Adicionar HiperLink, Buscar e Substituir, Configurar Layout, Criar Word... (+6)

Total de componentes mapeados: 387+
 
6. Projeto Piloto — Confirmação E-SANIAGRO
Primeiro projeto a ser gerado pela GABI. Código: PR2025-147 | Cliente: BRAVO

6.1 Objetivo
Executar a rotina de confirmação das notas de entrada (remessa) já consolidadas no ERP Rodopar, e lançar a movimentação das notas de saída (retorno) no E-SANIAGRO assim que forem autorizadas no SEFAZ.

6.2 Robôs do Projeto
Robô	Função	Fonte de Dados
Robô 1 — Coletor ERP	Coleta notas de entrada e saída do ERP	View 1027 e 1042 do ERP Rodopar
Robô 2 — Confirmação Entrada	Confirma notas de entrada no E-SANIAGRO	GRID_MONITORAMENTO_ENTRADA
Robô 3 — Lançamento Saída	Lança notas de saída no E-SANIAGRO	GRID_MONITORAMENTO_SAÍDA

6.3 Status de Controle
Status	Descrição
Pendente confirmação E-SANIAGRO	Nota aguardando processamento
Pendente nova confirmação E-SANIAGRO	Nota não encontrada — aguarda reprocessamento
Confirmação Entrada realizada E-SANIAGRO	Entrada confirmada com sucesso
Confirmação Saída realizada E-SANIAGRO	Saída confirmada com sucesso
Divergência XXXX no E-SANIAGRO	Divergência identificada — confirmação manual
Confirmação já Realizada	Operação já feita manualmente pelo usuário

7. Próximos Passos
Etapa	Ação	Ferramenta
1	Resolver instalação do Langflow	Python / pip
2	Instalar e configurar Neo4j	Neo4j Desktop
3	Modelar grafo de componentes no Neo4j	Cypher / Neo4j
4	Construir fluxo da GABI no Langflow	Langflow
5	Testar com spec da Isaniagro	GABI + RoboGenessis
6	Instalar Claude Code para acelerar desenvolvimento	Claude Code Terminal
7	Gerar Robôs 1, 2 e 3 da Isaniagro automaticamente	GABI


GABI — Genesis AI Builder Intelligence  |  RoboEasy  |  Confidencial  |  25/05/2026
